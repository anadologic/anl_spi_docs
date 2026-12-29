# SPI v1.0.0 timing on Nexys A7-100T

## Native interfaces

**Routed at 100 MHz on 28 December 2026.** Vivado 2023.2 build 4029153, Windows, `xc7a100tcsg324-1`, speed file 1.23. The batch build implements nexys_spi with the native engines, sensor sequencer, display and VIO. See [build identity and validation status](validation.md).

## Routed results

| Scope | Setup / max slack | Hold / min slack | Pulse width slack |
| --- | ---: | ---: | ---: |
| All timed paths | +1.169 ns | +0.033 ns | +3.750 ns |
| Within `sys_clk` | +2.640 ns | +0.033 ns | +3.750 ns |
| Within debug TCK | +25.846 ns | +0.096 ns | +15.250 ns |

There were zero failing endpoints across 5,208 setup, 5,186 hold and 2,883 pulse width checks. Total negative slack was zero for each. The limiting max path drives JD MOSI. The tightest hold path is inside the generated VIO. All 3,715 routable nets were fully routed with zero routing errors. Four debug bus skew checks passed with at least 9.234 ns slack.

The 100 MHz clock enters on E3. SPI edges come from clock enables in that domain. Both engines share this clock. The fixture switches between 50 and 10 system clocks per half cycle, giving 1 and 5 MHz. The slave runs internally with two synchronizer stages. These results do not establish Fmax or external slave input timing.

## Sensor I/O

The constraints apply independent 10 ns `set_max_delay -datapath_only` limits from clocked logic to six SPI outputs and from the two MISO pads to capture logic. Each pin must have a path with nonnegative slack for the batch build to pass. All 45 pin locations and I/O standards in `io.rpt` were compared with the supplied Nexys A7-100T master XDC and the JD assignment.

| Path | ADXL362 slack | JD gyro slack |
| --- | ---: | ---: |
| SCLK output | +3.346 ns | +1.294 ns |
| CS output | +4.097 ns | +1.328 ns |
| MOSI output | +2.717 ns | +1.169 ns |
| MISO input | +4.872 ns | +2.673 ns |

At 5 MHz a falling edge driving the sensor response precedes the rising sample by 100 ns. The two 10 ns FPGA budgets and the sensor output-valid times below leave 45 ns for the accelerometer and 30 ns for the gyro for board delays, relative clock skew and uncertainty. These are design budgets. Board-level setup, hold, loading and signal quality still require measurement.

| Parameter | ADXL362 mode 0 | L3G4200D mode 3 | Fixture |
| --- | ---: | ---: | ---: |
| Maximum SCLK | 8 MHz | 10 MHz | 5 MHz |
| CS setup minimum | 100 ns | 5 ns | 200 ns nominal |
| CS hold minimum | 20 ns | 8 ns | 200 ns nominal |
| MOSI setup / hold minima | 20 / 20 ns | 5 / 15 ns | At least 100 ns each at the RTL boundary |
| MISO output-valid maximum | 35 ns | 50 ns | Both delays modeled in Questa |

Timing inputs come from ADXL362 Rev. G, Table 10, pp. 23–24, and L3G4200D Rev. 3, Table 7, p. 12. The ADXL362 table gives design targets at 25 °C and 2.0 V. The gyro table gives characterization values. The example uses the board's 3.3 V I/O. Allow for operating conditions and measure the fitted hardware before qualifying a rate.

## Exceptions and diagnostics

- `check_timing` reports zero missing clocks, unconstrained internal endpoints, multiple clocks per register or timing loops. The four asynchronous inputs are CPU RESET and SW0–SW2. Each feeds a two-stage `ASYNC_REG` synchronizer. Only the paths into the first stages are cut. The 32 LED and display outputs have no synchronous receiver and are excluded from timing.
- Vivado flags both MISO pins as having partial input delay. The max-only datapath limits above check the FPGA legs. No external min-delay or source-synchronous hold model is applied. The slower, enable-based protocol separates a sample from the next data transition by at least half a cycle during normal transfers.
- The separate unconstrained path table lists one group of 257 max and min endpoints into debug TCK. The reported starts are `BSCANE2` SHIFT and TDI inside the generated JTAG debug hub. This group has no specified launch clock. The SPI and sensor logic run on `sys_clk`.
- CDC analysis reported 13 synchronized single-bit and two synchronized reset crossings, all informational. Four single-bit crossings are the board inputs. The remainder belong to debug logic. Both MISO paths are bounded as described above.
- There were zero errors and zero critical warnings. The DRC report has three `PDCN-1569` LUT equation warnings and one `RTSTAT-10` unloaded-net warning under the debug hub. Four `LUTAR-1` methodology warnings also concern debug FIFO resets. These warnings remain visible. The generated VIO synthesis log also reports unused ports, constant tie-offs and a floorplanning advisory. Top-level synthesis reports only the parallel synthesis threshold message.
- Vivado's power estimator warned about assumed reset activity. No power figure is claimed. The bus skew advisory is covered by the separate skew report.

The [reproduction commands](reproduction.md#hardware-builds) generate `timing.rpt`, `check_timing.rpt`, `route.rpt`, `bus_skew.rpt`, `io.rpt`, `cdc.rpt`, `drc.rpt`, `methodology.rpt` and one report per SPI pin under `out/build/`.

## AXI4-Lite with MicroBlaze

**Routed at 100 MHz on 28 December 2026.** Vivado 2023.2 build 4029153 implemented soc_wrapper on `xc7a100tcsg324-1`. All 7,868 routable nets were fully routed with zero routing errors. The project used the default synthesis and implementation strategies. All 27 routed pins match the Nexys A7-100T master XDC and PmodGYRO J1 assignment.

| Check | Worst slack | Failing endpoints | Total endpoints |
| --- | ---: | ---: | ---: |
| Setup | +0.622 ns | 0 | 12,386 |
| Hold | +0.038 ns | 0 | 12,380 |
| Pulse width | +3.750 ns | 0 | 4,522 |

All three total negative slacks were zero. The limiting setup path runs from MicroBlaze to local BRAM. The limiting hold path is inside the MicroBlaze Debug Module (MDM).

The AXI example XDC uses the same independent 10 ns I/O limits and sensor timing assumptions as the native design. Firmware uses 1 MHz and 5 MHz. At the faster rate the half cycle is 100 ns. The hardware divider permits other settings, which need separate timing review.

| Path | ADXL362 slack | JD gyro slack |
| --- | ---: | ---: |
| SCLK output | +2.048 ns | +1.423 ns |
| CS output | +2.845 ns | +2.343 ns |
| MOSI output | +1.922 ns | +1.394 ns |
| MISO input | +4.621 ns | +3.533 ns |

### Timing and crossing review

- The unconstrained path table is empty. Vivado reported no missing clocks, unconstrained internal endpoints or timing loops. CPU RESET and SW2 are asynchronous inputs, and the 16 LEDs have no synchronous receiver. The router synchronizes SW2 through two flip-flops before GPIO. Both MISO pins have the max-only timing limits described above, so `check_timing` reports two partial input delays. External setup and hold need instrumentation.
- The regular and waiver-disabled CDC reports both show 15 informational CDC-3 crossings and no warning or critical entries. The waiver report is empty. MDM debug clocks are grouped asynchronously to `sys_clk`. The methodology report retains two `LUTAR-1` warnings inside MDM JTAG control and one `TIMING-9` unknown crossing warning. The [board tests](validation.md) exercised JTAG with both XSCT and Vivado. The methodology warnings remain open.
- The build reports zero errors and zero critical warnings. Bitstream DRC reports one `RTSTAT-10` warning for 40 nets with no routable loads under SmartConnect. Additional generated-IP messages include empty reset waiver targets, shift register optimization, unused ports and the low-area SmartConnect limitation on WRAP bursts. The test uses individual word accesses to the mailbox. Power estimation assumes reset activity.

See `out/build/axil/` for `timing.rpt`, `check_timing.rpt`, `cdc.rpt`, `all_cdc.rpt`, `clocks.rpt`, `waivers.rpt`, `drc.rpt`, `methodology.rpt`, `route.rpt`, `io.rpt` and eight per-pin reports.

[Hardware validation](validation.md) · [Reproduction](reproduction.md) · [Overview](../README.md)
