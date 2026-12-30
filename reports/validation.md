# SPI on the Nexys A7-100T

**29 December 2026 · USB-JTAG · Vivado and Vitis 2023.2 · Windows**

Both the native and MicroBlaze AXI4-Lite designs read the onboard ADXL362 and a PmodGYRO on JD at programmed SCLK rates of 1 and 5 MHz. **All four final motion windows passed.** Each contained 50 snapshots with the expected IDs, configuration, fresh samples and advancing on-chip loopback counts. The first MicroBlaze attempt fell short of the motion thresholds at 5 MHz and is [recorded separately](#first-attempt-and-repeat).

These results were recorded for v1.0.0. Version 1.0.1 changes no RTL, driver, firmware or board design file, so they apply to it as well. The board tests were not repeated for v1.0.1.

[All 700 snapshots (CSV)](nexys_a7_20261229.csv) · [Image hashes and reproduction](reproduction.md) · [Timing](timing.md) · [Utilization](utilization.md) · [Simulation](verification.md)

## Hardware setup

<a href="../docs/images/nexys-a7.jpeg"><img src="../docs/images/nexys-a7.jpeg" width="420" alt="Nexys A7-100T with PmodGYRO in JD next to the USB cable. The eight red digits show Ad1d F2d3 and the green LD15 indicator is lit."/></a>

*The bench photograph shows the native design displaying `Ad1d F2d3`. The first six digits identify the accelerometer and the final two identify the gyro. The capture logs supply the rate, progress and motion measurements.*

The host found one Digilent Nexys A7-100T and one XC7A100T. The FPGA used the 100 MHz system clock. Both images were loaded into volatile FPGA memory. The PCB revisions were not recorded.

| Select | Target | SPI format | CS / SCLK / MOSI / MISO |
| --- | --- | --- | --- |
| CS0 | Onboard ADXL362 | Mode 0, MSB first | D15 / F15 / F14 / E15 |
| CS1 | PmodGYRO J1, L3G4200D | Mode 3, MSB first | JD1 H4 / JD4 G3 / JD2 H1 / JD3 G1 |
| CS2 | On-chip SPI slave | Modes 0–3, both orders | Internal signals, two synchronizer stages |

The examples route each external clock to its own idle polarity. Both use 8-bit sensor words, a divider of 50 or 10 system clocks per SCLK half period and 20 system clocks for each CS delay. The general SPI engines leave all sensor commands to their host.

## Motion measurements

Each window required a raw span of **at least 100 counts on one accelerometer axis and 500 on one gyro axis**. For each axis, subtract the minimum from the maximum over the 50 snapshots. The table gives the largest span per sensor and the axes that produced it. The last three columns are changes in hardware counters from the first snapshot to the last of that window.

| Design | SCLK | Accel span | Gyro span | New accel samples | New gyro samples | Internal exchanges |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Native | 1 MHz | X 848 | X 28,201 | 516 | 591 | 1,070 |
| Native | 5 MHz | X 727 | Y 19,432 | 488 | 559 | 1,051 |
| AXI4-Lite | 1 MHz | Z 408 | Z 11,313 | 1,343 | 1,537 | 3,344 |
| AXI4-Lite | 5 MHz | X 553 | X 25,153 | 1,374 | 1,573 | 3,588 |

These four windows contain 200 host snapshots. Between their first and last readings the counters advanced by **3,721 accelerometer samples, 4,260 gyro samples and 9,053 internal exchanges**. The host polls more slowly than the sensors. Differences in window length reflect the VIO and mailbox read times. The counts exclude gaps between windows and the initial boot checks.

![Signed X-axis accelerometer and gyro readings in the two successful 5 MHz motion captures, plotted against elapsed host time.](../docs/images/motion.svg)

## What each snapshot checks

| Check | Expected and observed result |
| --- | --- |
| Sensor identity | ADXL362 command `0B 00` followed by three dummy bytes returns `AD 1D F2`. Gyro command `8F` followed by one dummy byte returns `D3`. Packed value `AD1DF2D3`. |
| Configuration | ADXL362 FILTER_CTL and POWER_CTL read `13 02`. Gyro CTRL_REG1 and CTRL_REG4 read `0F 80`. Packed value `13020F80`. |
| Fresh readings | Data-ready precedes a six-byte XYZ burst. The ADXL362 uses `0B 0E` and the gyro uses `E8`. Both send low byte first. Sample counters advance between every pair of snapshots at a given rate. |
| Health | Mask status with `BF77` in hexadecimal. Expect `8F77` at 1 MHz and `AF77` at 5 MHz. This ignores two sample blink bits and the heartbeat. Bit 15 is set and bit 12 is clear. |
| Loopback | The controller and the selected FPGA slave exchange changing data in both directions. All four mode flags are set. Native fault counts stay at zero. MicroBlaze stays in the running state. |

### Native VIO

Before each rate, VIO asserted reset and verified that both sample counts, the link count and the fault count cleared. The sequencer then cycled four-byte full-duplex exchanges in all four modes, with both bit orders. The final stationary sweep passed again after the MicroBlaze tests. Releasing the VIO override returned speed selection to SW2.

### MicroBlaze and C driver

At each successful boot the C firmware checked reset values, byte enables, FIFO capacity and flush, then ran **22 four-word matrix frames**. Sixteen covered 8-bit words in both orders and all four modes at both rates. The remaining six exercised 1, 7, 9, 16, 31 and 32 bits at 5 MHz.

The fault tests sent 19 words through 16-word queues, checked overflow, underrun and zero fill, interrupted a slave word and aborted a paused master. The subsequent 12-byte interrupt-driven exchange verified both payloads. Each port recorded **three handler entries** and mask `0x07` for RX high, TX low and frame end. These are boot counts. Each normal scan then checked one on-chip exchange and polled the sensors.

Three captures used the base bitstream plus an ELF download. A fourth loaded the standalone image with firmware already in block RAM. That image started on its own and passed 50 snapshots per rate without a debugger reset, ELF download or processor start command. The host requested each mailbox copy with a new token and verified the acknowledgement before and after reading.

## First attempt and repeat

An initial XSCT launch matched both the MicroBlaze Debug Module and its processor. It stopped before firmware download and produced no samples. Selecting `MicroBlaze #0` explicitly resolved the ambiguity.

The first AXI motion sweep passed its link and ID checks at both speeds. At 1 MHz the spans reached 153 and 3,481 counts. At 5 MHz they reached only 31 and 79. The runner correctly **failed that sweep**. A power reset was reported around the change of images. The recorded counters advanced within each window. The logs cannot establish when power changed. A fresh programming run with continued tilt and rotation passed both rates using the same bitstream, ELF and thresholds.

## Reading the CSV

The [CSV](nexys_a7_20261229.csv) keeps every captured row in chronological order. Use only `native_motion` and `axi_motion` for the final motion results. The first attempted launch had no rows. Each run below contains 100 snapshots.

| Run | Motion required | 1 MHz | 5 MHz | Purpose |
| --- | --- | --- | --- | --- |
| `axi_stationary` | No | Pass | Pass | Base image plus firmware download |
| `native_stationary` | No | Pass | Pass | VIO, two rate resets |
| `native_motion` | Yes | Pass | Pass | Native motion results |
| `axi_attempt` | Yes | Pass | **Fail** | Insufficient motion at 5 MHz |
| `axi_motion` | Yes | Pass | Pass | Complete AXI motion repeat |
| `axi_standalone` | No | Pass | Pass | Firmware booted from block RAM |
| `native_return` | No | Pass | Pass | Native display restored |

- Group by `run` and `sclk_mhz`. `snapshot` runs from 1 to 50 per group. `window_pass` applies to the whole group. It includes motion thresholds only where required.
- `unix_ms` is host time in milliseconds since the Unix epoch. `status_hex`, `ids_hex` and `config_hex` are hexadecimal. The six axes are signed raw values. Sampling instants can differ between devices.
- Subtract successive counters modulo 65,536 for native and 4,294,967,296 for AXI. A forward step must be positive and less than half the modulus. Never subtract across a run or speed boundary.
- `errors` is the native hardware fault count. The five boot fields repeat the AXI diagnostics for that run. Blank cells mean the design has no such field. Do not sum repeated boot fields.

## Scope

The tests establish functional communication and response to movement on this board. They do not establish sensor calibration, measured SCLK frequency, pin setup and hold margins or external SPI slave operation. The FPGA slave shared the system clock with its master. The [simulation report](verification.md) covers asynchronous input timing, missing devices and CPU RESET. Physical unplug tests, a controlled reset sequence and electrical characterization remain separate checks.
