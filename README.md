# AnadoLogic SPI

**Full-duplex SPI master and slave for native VHDL and AXI4-Lite systems**

`anl_spi` · v1.0.1 · 30 December 2026

[**Open the datasheet (PDF)**](docs/anl_spi_datasheet.pdf) · [Download v1.0.1 documentation](https://github.com/anadologic/anl_spi_docs/releases/download/v1.0.1/anl_spi_docs_v1.0.1.zip) · [Native interfaces](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [License](LICENSE) · [Release notes](CHANGELOG.md)

Use the master to select a device and exchange one word or a continuous burst. Use the slave to respond to another controller. Each engine supports all four SPI modes and both bit orders. The host defines the command bytes, addresses and dummy words, so devices with different protocols can share one controller. The package includes synthesizable VHDL-93 source, Vivado IP Catalog packages for both AXI4-Lite peripherals and self-checking tests for Vivado XSim and QuestaSim.

![Native logic or a processor with AXI4-Lite FIFOs drives an independent SPI master or slave.](docs/images/architecture.svg)

## Choose an interface

| | Native master or slave | AXI4-Lite master or slave |
| --- | --- | --- |
| Host | Synchronous FPGA logic | 32-bit memory-mapped bus and portable C99 driver |
| Word size | Configurable native datapath, 1–32 active bits tested | 1–32 bits within the synthesized width |
| Flow control | TX ready/valid, RX completion pulse | Independent TX and RX FIFOs, 16 words each by default |
| Master framing | Assert `tx_last_i` for the final word | Write the final word to `TX_LAST` |
| Events | One-clock pulses | Polling or one level interrupt per port |

The master controls SCLK, the active-low select and three CS delays. At a 100 MHz system clock, 50 clocks per half period give 1 MHz and 10 give 5 MHz. Preload the slave response before selection. Allow for its input synchronizers when choosing SCLK and CS setup. See [slave timing](docs/native.md#slave-timing).

![Mode 0, two four-bit words under one chip select. The receiver samples on the rising edges.](docs/images/timing.svg)

## What was tested?

**Both designs passed at 1 and 5 MHz on a Nexys A7-100T.** In the final motion runs, the onboard ADXL362 returned `AD 1D F2` and the PmodGYRO on JD returned `D3` in every snapshot. The FPGA also checked full-duplex exchanges with its internal slave in modes 0–3 and both bit orders.

| Final motion test | 1 MHz | 5 MHz | On-chip exchanges during capture |
| --- | ---: | ---: | ---: |
| Native logic and VIO | 50/50 snapshots | 50/50 snapshots | 2,121 |
| MicroBlaze and AXI4-Lite | 50/50 snapshots | 50/50 snapshots | 6,932 |

All four windows exceeded both motion thresholds. The [bench photograph, measurements and earlier attempt](reports/validation.md) explain the result. The [complete CSV](reports/nexys_a7_20261229.csv) includes stationary and standalone tests. These are functional checks. External slave timing and sensor calibration require separate measurements.

## Inspect the evidence

| Report | Highlights |
| --- | --- |
| [Verification](reports/verification.md) | The regression passes in QuestaSim and Vivado XSim, with 98.39% merged RTL coverage by file in QuestaSim. XSim also checked 90 frames with the MicroBlaze firmware and CPU restart. |
| [Utilization](reports/utilization.md) | In the routed systems, the native master and slave used 222 and 125 LUTs. The AXI peripherals with FIFOs used 839 and 566 LUTs. |
| [Post-route timing](reports/timing.md) | Both designs met 100 MHz. Review pad budgets and remaining warnings. |
| [Hardware validation](reports/validation.md) | Sensor IDs, configuration, motion, loopback, fault recovery, interrupt delivery and boot from block RAM. |
| [Reproduction](reports/reproduction.md) | Test procedure, input fingerprints, image hashes and the IP Catalog checks across nine AMD families. |

## Commercial package

Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it. The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law.

The customer ZIP contains the same license, VHDL-93 RTL, the IP Catalog packages, self-checking tests, a [C99 driver](docs/axil.md#c99-driver), firmware, board examples and build scripts. This repository contains public documentation and measurement records. See the [documentation notice](NOTICE.md).

[AnadoLogic](https://www.anadologic.com/) · [Contact the engineering team](mailto:info@anadologic.com)
