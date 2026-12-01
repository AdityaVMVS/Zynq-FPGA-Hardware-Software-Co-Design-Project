# AXI4-Lite Peripheral and Linux Driver Co-Design (Zynq-7000)

A custom 32-bit multiplier is implemented in the programmable logic of a Zynq-7000 and exposed to software through an AXI4-Lite register interface. The same hardware is then driven three ways: from a bare-metal C program, from a Linux kernel module doing 32-bit MMIO, and from a Linux character driver that a normal user-space program opens as `/dev/multiplier`. The character driver is finally linked into the kernel so it registers at boot.

**Target:** Digilent ZYBO Z7-10 (`xc7z010clg400-1`, dual Cortex-A9 PS at 667 MHz, PL fabric clock 100 MHz).
**Tools:** Vivado 2023.1, Vitis (standalone BSP), PetaLinux 2023.1, Verilog, C, Python 3 (source checker).

The project was built as the ECEN 749 lab sequence (Labs 1–7); the reports were used as source material for this documentation and are not included. It does not claim that a syscall-based multiply is faster than a CPU multiply instruction. The point is the complete hardware/software path.

## Architecture

```mermaid
flowchart TB
    subgraph PS["Processing System (Cortex-A9)"]
        APP["devtest.c (user space)"]
        DEV["/dev/multiplier<br/>character device"]
        DRV["multiply.c kernel driver<br/>ioremap + ioread8/iowrite8"]
        BM["helloworld.c (bare metal)<br/>MULTIPLY_mWriteReg / mReadReg"]
        APP -- "open/write/read" --> DEV --> DRV
    end
    subgraph PL["Programmable Logic"]
        AXI["multiply_v1_0_S00_AXI<br/>AXI4-Lite slave, 4 x 32-bit regs"]
        MUL["32x32 multiplier<br/>(2 register stages)"]
        AXI -- "slv_reg0, slv_reg1" --> MUL -- "slv_reg2" --> AXI
    end
    DRV -- "GP0 master, 0x43C00000" --> IC["AXI interconnect"]
    BM -- "GP0 master, 0x43C00000" --> IC
    IC --> AXI
```

Control flow for one product under Linux (7 x 2):

1. `devtest` writes 8 bytes (operand A, operand B, little-endian) to `/dev/multiplier`.
2. The driver copies them with `get_user` and writes them one byte at a time to base + 0..7 (`iowrite8`).
3. Each byte store is an AXI4-Lite write with a single write-strobe bit set; the slave updates that byte of `slv_reg0`/`slv_reg1`.
4. The PL computes `slv_reg0 * slv_reg1`; the low 32 bits appear in `slv_reg2` two clocks later.
5. `devtest` reads 12 bytes; the driver reads base + 0..11 (`ioread8`) and returns A, B and the product. `devtest` decodes and compares.

## Hardware interface

Base address `0x43C00000`, 64 KiB window (from the block design). The slave decodes only address bits [3:2], so the 16-byte bank aliases through the window; software uses the offsets below.

| Offset | Register | Access | Contents |
| --- | --- | --- | --- |
| `0x00` | `slv_reg0` | R/W | Operand A |
| `0x04` | `slv_reg1` | R/W | Operand B |
| `0x08` | `slv_reg2` | R | Low 32 bits of A x B (writes ignored) |
| `0x0c` | `slv_reg3` | R/W | Scratch; not the upper product word |

## Implementation notes

**RTL** (`hardware/ip/multiply_1_0/hdl/multiply_v1_0_S00_AXI.v`). Vivado's generated AXI4-Lite slave template, modified so `slv_reg2` is no longer writable and is instead loaded from `tmp_reg <= slv_reg0 * slv_reg1; slv_reg2 <= tmp_reg;`. The product therefore passes through two register stages, giving a two-clock result latency after an operand update. There is no done flag.

**Bare metal** (`software/baremetal/multiply_test/helloworld.c`). Sweeps both operands over 0..16 using the IP's generated access macros and prints A, B and the product over UART. It prints results for inspection and does not assert them.

**Kernel MMIO module** (`software/linux/mmio/`). Lab 5 module using `ioremap`, `iowrite32`, `ioread32` to compute 7 x 2 in kernel space.

**Character driver** (`software/linux/chardev/multiply.c`). Registers a dynamic-major character device. `write` accepts up to 8 bytes (operands), `read` returns up to 12 bytes (operands + product), via `get_user`/`put_user` and byte-wide MMIO. It does not create the device node; run `mknod` with the major number from the boot log.

**Built-in integration** (`software/linux/builtin/`). The same driver packaged with a Kconfig entry and Makefile for `drivers/multiplier_driver/`, enabled with `CONFIG_MULTIPLIER_DRIVER=y`, so `module_init` runs during kernel start-up. See [builtin/README.md](software/linux/builtin/README.md) for the exact kernel-tree edits.

**Host-side checks** (`tools/check_sources.py`, `software/linux/userspace/devtest.c`). The checker validates IP file references, block-design device/tool version and VLNV, the `0x43C00000`/64K mapping, and that the built-in driver copy matches the loadable one. `devtest` runs all 289 operand pairs (0..16 x 0..16), checks transfer lengths, operand read-back and product, and returns non-zero on any failure.

### Design choices and their consequences

| Choice | Consequence |
| --- | --- |
| Product held in a read-only register, loaded through a registered stage | Two-cycle latency and no done flag. The generated `Reg_SelfTest` (write then read back every register) cannot pass, so correctness is checked with operand/product comparisons instead |
| Byte-wide MMIO in the character driver, matching the lab's byte interface (write bytes 0-7, read bytes 0-11) | Exercises the AXI write strobes. A transaction costs 8 byte writes and 12 byte reads; reads are not an atomic snapshot |
| Fixed physical address in the driver | No device-tree binding or `request_mem_region`; only valid for this address map |
| Driver ignores the file offset | Every call addresses the register bank base; the device is not seekable |

The design rationale behind these choices is not recorded in the lab material; the table states what the code does, not why it was chosen.

## Repository structure

```text
hardware/
  ip/multiply_1_0/    Packaged IP: Verilog, component.xml, Vitis drivers, example designs
  vivado/             lab4_block_design.bd, recreate.tcl
  board/              ZYBO Z7 PS preset
  constraints/        Pin constraints for the earlier GPIO labs
software/
  baremetal/multiply_test/   Vitis standalone application
  linux/mmio/                Lab 5 32-bit MMIO modules
  linux/chardev/             Lab 6 character driver (+ original-report copy, .txt)
  linux/userspace/           devtest.c, 289-case test
  linux/builtin/             Kconfig/Makefile/driver for in-kernel build
petalinux/            Recipe draft and notes (not a buildable project)
examples/gpio/        MicroBlaze GPIO programs from Labs 1-2
docs/
  validation.md       Recorded results and outstanding checks
  evidence/           Screenshots from the lab runs and transcribed excerpts, by lab
tools/check_sources.py
```

## Prerequisites

- Vivado and Vitis 2023.1 (block design records this version); ZYBO Z7-10, USB-UART, SD card, serial terminal at 115200 baud.
- PetaLinux 2023.1 and its ARM toolchain for Linux work (the reference boot screenshot shows `2023.1+release-S05010539`).
- Host checks only need Python 3 and GCC.

## Build and run

**1. Host checks (no hardware):**

```sh
python3 tools/check_sources.py
gcc -std=c11 -Wall -Wextra -Werror -O2 software/linux/userspace/devtest.c -o devtest
```

**2. FPGA design:**

```sh
vivado -mode batch -source hardware/vivado/recreate.tcl
```

Creates a project in `build/vivado/`, registers the IP, opens and validates the block design and generates the wrapper. This script has not been run in Vivado. Run synthesis, implementation and bitstream generation, then export the XSA.

**3. Bare metal:** create a standalone Cortex-A9 application in Vitis from the XSA, include the `multiply` driver, and import `software/baremetal/multiply_test/`. Observe the UART output.

**4. Linux:** PetaLinux build with this hardware, boot from SD (`BOOT.BIN`, `image.ub`, `boot.scr`; not stored here). The complete PetaLinux project is not in the repository (see Missing resources).

**5. Loadable driver**, built against the board's configured kernel tree:

```sh
make -C software/linux/chardev KDIR=/path/to/kernel/build \
     ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-
```

On the board, as root:

```sh
insmod multiply.ko
dmesg | tail                 # reports the dynamic major number
mknod /dev/multiplier c <MAJOR> 0
./devtest                    # cross-compiled; optional argument: device path
```

Expected final line: `289 cases: 289 passed, 0 failed`. The `mmio` and `chardev` modules share the name `multiply` and the same registers; load one at a time. For the built-in variant, follow [software/linux/builtin/README.md](software/linux/builtin/README.md).

## Verification and results

| Evidence | Source | What it shows | Limit |
| --- | --- | --- | --- |
| Bare-metal sweep, operands 0..16 | [Lab 3 UART capture](docs/evidence/lab3/report-image2.png) | Operand and product lines on the serial console | Screenshot only; the program does not assert |
| Linux boot to login | [Lab 4](docs/evidence/lab4/report-image1.png) | PetaLinux 2023.1 boots with the PL design | Build configuration not recorded |
| Kernel MMIO | [Lab 5](docs/evidence/lab5/report-image1.png) | 7 and 2 written, 14 read back | One operand pair |
| Character driver | [Lab 6](docs/evidence/lab6/) | Registration, source, interactive tests | Not a complete automated-test transcript |
| Built-in registration | [Lab 7](docs/evidence/lab7/report-image1.png), [excerpt](docs/evidence/lab7/boot-registration-excerpt.txt) | Driver messages printed during kernel init (major 244) | Original kernel tree/config missing |
| Image size | [Lab 7](docs/evidence/lab7/report-image2.png), [CSV](docs/evidence/lab7/image-sizes.csv) | `image.ub` 17,616,680 B to 16,514,804 B after disabling networking, multimedia and sound: 1,101,876 B (about 1.05 MiB) | Whole-image size; does not isolate which option saved what. The original Lab 7 write-up quoted about 1 KB, which does not match its own screenshot |
| `check_sources.py` | Run in this repository | 12 IP file references, VLNV, address map and driver-copy consistency pass | Source consistency only; no simulation or build |
| `devtest.c` host build | `gcc -Wall -Wextra -Werror` | Compiles cleanly; fails with an error when the device is absent | No hardware access |

**Not yet established:** a full 289-case run of the current `devtest.c` on the board; a Vivado rerun of `recreate.tcl`; a target build of the built-in integration from this repository; byte-lane, overflow-truncation and timing tests. See [docs/validation.md](docs/validation.md).

## Known limitations

- Single client only: the driver has no lock, and a write/read pair is not atomic. Byte writes expose intermediate operand values.
- Products wider than 32 bits are truncated; there is no overflow flag.
- Fixed address, no region reservation, no device-tree binding; the device node is created manually.
- Result latency is two clocks after an operand update and is not signalled by a handshake. The several AXI transactions between the last operand write and the first product read should exceed this, but the timing was not measured.

## Missing resources

| Item | Needed for | Essential? |
| --- | --- | --- |
| Complete PetaLinux project (config, device tree, kernel revision) | Reproducing the Linux image | Yes, for a full rebuild |
| Original Lab 7 kernel edits / `.config` | Rebuilding the built-in variant | Yes, for the built-in claim |
| Full `devtest` transcript from the board | Confirming the 289-case pass | Yes |
| Vivado utilization/timing reports, simulation log | Quantifying the PL design | Optional |
| Waveform of an AXI write/read | Showing the 2-cycle latency | Optional |

## Attribution and licensing

Developed as part of the ECEN 749 lab sequence; the original lab reports are not published here. See [LICENSE](LICENSE) for the repository license. Xilinx-generated files (IP template, BSP application and platform code) and GPL-declared Linux modules keep their original notices; the repository license does not override them.
