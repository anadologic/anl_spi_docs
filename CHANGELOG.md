# AnadoLogic SPI release notes

## Engineering preview · 29 December 2026

This first public documentation set covers the independent VHDL-93 SPI master and slave, the AXI4-Lite wrappers, the C99 driver interface and two Nexys A7-100T examples. The [datasheet](docs/anl_spi_datasheet.pdf) summarizes integration and test results.

| Evidence | Scope |
| --- | --- |
| [Interfaces](docs/native.md) | Modes 0–3, both orders, configurable word length and chip-select timing. The [register guide](docs/axil.md) covers FIFO behavior, interrupts and programming. |
| [Simulation](reports/verification.md) | Seven Questa benches, 98.39% merged RTL coverage, native board model and a 90-frame MicroBlaze XSim regression across two boots. |
| [Implementation](reports/timing.md) | Both complete systems routed at 100 MHz. The [utilization report](reports/utilization.md) separates engine counts from board and debug logic. |
| [Board tests](reports/validation.md) | Both designs passed dual-rate motion sweeps with the ADXL362 and PmodGYRO. The [data](reports/nexys_a7_20261229.csv) include a failed motion attempt and its repeat, stationary runs and the standalone firmware boot. |
| [Reproduction](reports/reproduction.md) | Input fingerprints, image hashes, independent simulation checks and the hardware procedure. |

The tested external connections use the master. Both slave implementations were exercised on the FPGA through an internal connection. Applications that expose slave pins need their own I/O timing analysis and external controller tests.

This preview has no assigned commercial release number. See the [documentation notice](NOTICE.md).
