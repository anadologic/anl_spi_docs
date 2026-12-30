# AnadoLogic SPI release notes

## 1.0.1 · 30 December 2026

The RTL, C driver, firmware, board designs and register map are identical to 1.0.0. Existing designs need no change.

- **Simulation in Vivado.** The self-checking benches now also pass in Vivado XSim 2023.2. The 1.0.0 AXI4-Lite wrapper benches reported false register read failures there because XSim corrupted an expected value that the bench held across a `wait`. The SPI registers were correct. A new script runs the quick or full regression in XSim. See the [verification report](reports/verification.md#vivado-xsim-regression).
- **Test coverage.** Both wrapper benches now also check that an interrupt acknowledge with byte lane 0 disabled leaves the event pending. The RTL already behaved this way.
- **Vivado IP Catalog.** The AXI4-Lite master and slave are supplied as packaged IPs with configuration dialogs, clock, reset and level-interrupt interfaces. See the [package checks](reports/reproduction.md#ip-catalog-packages).
- **License.** Individuals can now purchase the IP as well as organizations. The text states that projects, products, units, sites and locations are unlimited and that redistribution, resale and sharing are prohibited. It adds a limitation of liability and governing law. The [license](LICENSE) is published with the public documentation so it can be read before purchase.

## 1.0.0 · 29 December 2026

This release provides the independent VHDL-93 SPI master and slave, the AXI4-Lite wrappers, the portable C99 driver and two Nexys A7-100T examples. The [datasheet](docs/anl_spi_datasheet.pdf) summarizes integration and test results.

| Evidence | Scope |
| --- | --- |
| [Interfaces](docs/native.md) | Modes 0–3, both orders, configurable word length and chip-select timing. The [register guide](docs/axil.md) covers FIFO behavior, interrupts and programming. |
| [Simulation](reports/verification.md) | Seven Questa benches, 98.39% merged RTL coverage, native board model and a 90-frame MicroBlaze XSim regression across two boots. |
| [Implementation](reports/timing.md) | Both complete systems routed at 100 MHz. The [utilization report](reports/utilization.md) separates engine counts from board and debug logic. |
| [Board tests](reports/validation.md) | Both designs passed dual-rate motion sweeps with the ADXL362 and PmodGYRO. The [data](reports/nexys_a7_20261229.csv) include a failed motion attempt and its repeat, stationary runs and the standalone firmware boot. |
| [Reproduction](reports/reproduction.md) | Input fingerprints, image hashes, independent simulation checks and the hardware procedure. |

### Integration and limitations

- Use a separate top-level output enable for shared MISO. Preload the first response and budget the slave input synchronizers when setting CS setup and SCLK.
- Both slaves ran internally with their matching master. Physical tests used the external master pins at programmed rates of 1 and 5 MHz. The asynchronous slave tests at 10 MHz were simulations. Pin timing, external slave interoperability, sensor calibration and long-duration operation need separate qualification.
- The two board examples support motion and stationary checks. The AXI example selects MicroBlaze #0 explicitly and supports startup directly from initialized block RAM.
- Rebuild the FPGA images and standalone firmware with the documented tools. The package excludes vendor software, binary firmware and generated projects.

Use of the purchased source is governed by the commercial license supplied with the customer package.
