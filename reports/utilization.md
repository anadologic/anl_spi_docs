# SPI v1.0.0 utilization on Nexys A7-100T

## Native interfaces

**28 December 2026 · Vivado 2023.2 build 4029153 · XC7A100T-CSG324-1**

The project uses the default synthesis and implementation strategies with automatic incremental synthesis disabled. The native master uses 8-bit words and three selects. The internal slave uses 8-bit words and two synchronizer stages. Both run from 100 MHz. The top includes sensor sequencing, the test pattern generator and comparators, LEDs, multiplexed display, one VIO and its debug hub.

## Complete routed design

| Resource | Used | Available | Use |
| --- | ---: | ---: | ---: |
| Slice LUTs | 1,784 | 63,400 | 2.81% |
| Slice registers | 2,833 | 126,800 | 2.23% |
| Occupied slices | 850 | 15,850 | 5.36% |
| Block RAM tiles | 0 | 135 | 0% |
| DSPs | 0 | 240 | 0% |
| Bonded I/O | 45 | 210 | 21.43% |
| BUFGCTRL | 2 | 32 | 6.25% |

Of the 1,784 LUTs, 1,760 implement logic and 24 implement distributed RAM in the debug hub.

## Routed hierarchy

| Instance | LUTs | Flip-flops |
| --- | ---: | ---: |
| `fixture` including both engines | 477 | 578 |
| ↳ `controller` native master | 222 | 91 |
| ↳ `peer` native slave | 125 | 55 |
| `monitors` VIO | 809 | 1,471 |
| `dbg_hub` | 448 | 741 |
| Top-level logic outside submodules | 51 | 43 |

The engine rows are included in `fixture`. Hierarchical LUT counts can overlap due to packing. The totals above come from Vivado's full-design utilization report. Fixed word length and CS timing allow optimization in this configuration. Standalone resource use will vary with integration. The SPI FIFO and AXI4-Lite wrappers are outside this build.

Reproduce using the [build instructions](reproduction.md#hardware-builds). The raw reports are `out/build/utilization.rpt` and `out/build/hierarchy.rpt`. See [timing](timing.md) and [validation](validation.md) for scope and build identity.

## AXI4-Lite with MicroBlaze

**28 December 2026 · Vivado 2023.2 build 4029153 · XC7A100T-CSG324-1**. The system runs at 100 MHz. Both wrappers support up to 32 bits per word and contain 16-word TX and RX FIFOs. The master has three selects. The internal slave has two synchronizer stages.

| Resource | Used | Available | Use |
| --- | ---: | ---: | ---: |
| Slice LUTs | 4,682 | 63,400 | 7.38% |
| Slice registers | 3,964 | 126,800 | 3.13% |
| Occupied slices | 1,708 | 15,850 | 10.78% |
| Block RAM tiles | 33 | 135 | 24.44% |
| DSPs | 3 | 240 | 1.25% |
| Bonded I/O | 27 | 210 | 12.86% |
| BUFGCTRL | 3 | 32 | 9.38% |

| Selected routed instance | LUTs | Flip-flops | RAMB36 | DSPs |
| --- | ---: | ---: | ---: | ---: |
| `ctrl` AXI master, including FIFOs and engine | 839 | 525 | 0 | 0 |
| `peer` AXI slave, including FIFOs and engine | 566 | 403 | 0 | 0 |
| `mb` MicroBlaze | 1,339 | 1,113 | 0 | 3 |
| `sc` SmartConnect | 1,180 | 1,064 | 0 | 0 |
| `dbg` MicroBlaze Debug Module | 318 | 374 | 0 | 0 |
| `ram` local program/data memory | 8 | 12 | 32 | 0 |
| `data` mailbox memory | 4 | 5 | 1 | 0 |

Each SPI instance uses 46 LUTs as distributed RAM. The processor subsystem accounts for all block RAM and DSP use. The release executable uses 13,356 bytes of text, 328 bytes of initialized data and 3,596 bytes of BSS according to `mb-size`. All three ELF load segments fit in the 128 KiB local memory. The separate mailbox holds 4 KiB.

The complete design uses 4,388 logic LUTs, 160 LUTRAMs and 134 shift register LUTs. Hierarchical counts depend on placement and packing. See `out/build/axil/utilization.rpt` and `out/build/axil/hierarchy.rpt` for the complete reports.

[Hardware validation](validation.md) · [Reproduction](reproduction.md) · [Overview](../README.md)
