# SPI verification report

**v1.0.1 · PASS · 30 December 2026 · QuestaSim 10.7c and Vivado XSim 2023.2, 64-bit Windows**

The v1.0.1 benches ran against the unchanged v1.0.0 RTL. The quick and full Questa regressions both returned exit code 0 with zero errors and zero warnings, and both profiles passed in XSim with the same counts. The merged coverage summary is identical to that of v1.0.0. No other IP checkout was required.

## Reproduction

From the implementation project root, run `vsim -c -do "do sim/run.do full"`. The macro uses a local library, `vcom -93 +cover=bsceft` for RTL, `vcom -2008` for verification code and 1 ps resolution. The full run ends with `SPI REGRESSION PASS full`. Each bench runs in a separate simulation with a watchdog.

The generated `out/sim/full/` contains `questa.log`, one UCDB and coverage reports per bench, plus merged `spi.ucdb`, `coverage.txt` and `coverage_details.txt`. Replace `full` with `quick` for the reduced matrix or with an individual bench name below. Counts in this report come from the full profile.

## Vivado XSim regression

The XSim script runs the same seven benches as Questa, followed by the native board bench. Every count in this report for the native, FIFO, AXI4-Lite and native board tests was identical in both simulators. XSim supplies no coverage figure here.

The v1.0.0 wrapper benches failed in XSim with messages such as `R response 0 data 00001F00 expected 0 00000000`. The core returned the correct reset value. The expected value, held in a procedure constant across a `wait`, had changed inside the simulator. The other five benches passed. From v1.0.1 the AXI model keeps expected values in integers and recomputes its random sweep from the seed. The Questa stimulus did not change.

Run `vivado -mode batch -source sim/xsim.tcl` from the implementation project root, or add `-tclargs quick` for a short run. Look for `SPI XSIM PASS`. XSim itself can exit with code 0 after a failed assertion, so the script checks the transcript, counts the completed cases and sets the exit code.

## Native results

| Bench | Checked traffic | Last completion time |
| --- | --- | --- |
| master | 280 modeled transactions, 810 completed words | 2.778715001 ms |
| slave | 357 CS intervals, 351 completed words, four partial words, five underruns | 0.571775001 ms |
| link | 256 four-word frames, 1,024 words per direction | 2.229684701 ms |

The wire model uses independent bit ordering and expected data. It does not import DUT helpers. Every mode, both bit orders and every active width from 1 through 32 were exercised in the full sweeps.

- **Master.** Checked clock and CS state every system clock, first bit, input sampling, three selects, one-clock pulses, continuous operation, a word arriving on the final edge, stalls, abort and reset from all FSM states. Checked divider loading on the launch edge, zero writes, mid-frame configuration changes and CS intervals of 1 through 65,535 clocks at selected points. The `0xFFFFFFFF` divider test observes the beginning of a transfer before reset. It does not wait for that entire period.
- **Device transactions.** The master exchanged mode 0 ADXL362 ID bytes `0B 00 00 00 00` with modeled response `xx xx AD 1D F2` and mode 3 PmodGYRO ID bytes `8F 00` with response `xx D3`. Additional traffic covered writes and a six-byte burst. These are pin-level test vectors. No sensor command or register logic is part of the core.
- **Slave.** With two synchronizer stages at 100 MHz, checked 10 MHz SCLK at ten external phases in 1 ns steps and additional fractional offsets. Tested high and low intervals of 50 ns and unequal intervals of 61.3 and 92.7 ns. The 10 MHz scenarios included 50 ns CS setup, 25 ns hold, 50 ns inactive and a MISO check 5 ns before sampling. Verified immediate pad release, zero-clock selection, partial-word discard and recovery, response prefetch and zero fill. The underrun cases still receive data.
- **Link.** The master uses a 10 ns system clock and two slaves share a 9.4 ns system clock with two and three synchronizer stages respectively. Checked concurrent opposite-direction data, selected slave isolation, high impedance between transactions and SCLK half periods of 50, 60, 70 and 80 ns.

The slave count includes two selections with no word or abort event. One had no clocks. The other returned to CPOL without a preceding launch edge in one-bit mode 3. A separate reset check interrupted an eight-bit word after its first sample and verified immediate synchronous release without a completion pulse.

## FIFO and AXI4-Lite results

The FIFO bench compared against a shifting reference queue for **20,741 cycles**. Tested width/depth pairs were 1/1, 8/3, 17/7, 32/16 and 33/32. Each case includes 4,096 randomized cycles plus directed reset, flush, empty pop, full rejection, simultaneous full replacement and wraparound checks.

| Wrapper | SPI bits | TX/RX depth | Address bits | Completed writes | Completed reads | Checked frames | Last completion time |
| --- | ---: | --- | ---: | ---: | ---: | ---: | ---: |
| Master | 8 | 16/16 | 6 | 939 | 768 | 64 | 0.197615001 ms |
| Master | 32 | 3/5 | 32 | 2,631 | 2,104 | 256 | 1.460615001 ms |
| Slave | 8 | 16/16 | 6 | 703 | 820 | 84 | 0.178085001 ms |
| Slave | 32 | 3/5 | 32 | 1,841 | 2,348 | 265 | 1.451645001 ms |

The standalone wrapper benches completed **12,154 AXI transactions**, including expected error responses. Version 1.0.1 adds one write to each of the four cases, which checks that an interrupt acknowledge with byte lane 0 disabled leaves the event pending. The master frame count covers the monitored three-word sweep. The slave frame count includes directed pin tests. The end-to-end wrapper link below is counted separately.

- The AXI driver checks AW-first, W-first and simultaneous arrivals, delays of 0–4 clocks, response stalls of 0–7 clocks, early READY, held VALID, concurrent reads and writes, all 16 WSTRB patterns, illegal offsets and access directions, invalid configuration, full TX rejection and reset during pending transactions.
- The master bench independently checks pin timing, CS selection, final-word flags and continuous data while changing a divider. It checks disable on the first eligible launch, paused-frame abort, flush with lookahead, a pop coincident with arrival at full RX, flush on the arrival edge, overrun preservation and stable read data during a flush.
- The slave bench checks disabled MISO, prefilled responses, RX ordering, threshold interrupts, underrun, overflow, partial frames, recovery and simultaneous frame-end set with a software clear.
- The wrapper link uses two independent AXI interfaces and 10 ns and 9.6 ns clocks. The 1-bit, depth-one case passed eight frames. The 32-bit, depth-three case passed 256 frames. Together they delivered **776 words per direction** through the actual FIFOs and pins. The two cases completed at 0.004401601 ms and 1.415860801 ms respectively.

## Measured coverage

Questa reported **98.39% merged code coverage by file** with no manual exclusions. All native master, slave and FIFO RTL metrics reached 100% across the merged runs.

| Metric | Hit | Total |
| --- | ---: | ---: |
| Statements | 319 | 319 |
| Branches | 199 | 199 |
| Condition terms | 66 | 67 |
| Expression terms | 37 | 37 |
| Recognized FSM states | 6 | 6 |
| Recognized FSM transitions | 12 | 12 |
| Toggle bins | 3,275 | 3,565 |

The missing condition term is the elaboration-time `C_IS_MASTER` true case inside the slave-only address filter. Access tests cover both the master's implemented addresses and the slave's rejected addresses. Unhit toggles are confined to the AXI frontend and wrappers. They include reserved bits, selection and threshold bits beyond the tested configurations, constant PROT inputs, a timing bit and the low response-code bits common to OKAY and SLVERR.

## Seeds and negative checks

The deterministic 32-bit xorshift seeds are `5A21C084` for the master, `19950217` for the slave, `0BADF00D` for the native link, `2C31A005` for AXI sequencing, `2112A5C1` and `1789A10F` for the wrapper data sweeps and `DEC12026` for the wrapper link. The FIFO seed is decimal 2026 plus depth.

Run `vsim -c -do "do sim/run.do fault master"` to force MOSI low in simulation. Replace `master` with any individual bench name for its corresponding fault. All seven forced-fault runs produced the intended assertion failure and exit code 1. The master and slave detected serial data mismatches, the native link detected incorrect RX data, the FIFO detected an incorrect ready flag, the standalone wrappers detected pin mismatches and the wrapper link detected incorrect readback. These runs are outside the passing coverage databases.

For v1.0.1, nine isolated copies of the RTL each received one fault: ignored write strobes, a missing word-length limit, a dropped bit-order bit, a missing error response on a full TX FIFO, a disabled overrun event, an interrupt acknowledge that ignores its byte lane, an inverted master sample edge, a disabled partial-word event and an ignored FIFO flush. Questa rejected all nine with exit code 1. The v1.0.0 benches did not detect the acknowledge fault, which is why the check above was added. The XSim script was tried on the inverted sample edge and ignored write strobes and rejected both with exit code 1.

## Native Nexys A7 example

Run `vsim -c -do "do sim/nexys_a7.do"` for the separate board bench. This run is outside the seven-bench coverage results above. It was repeated on 30 December 2026 in QuestaSim 10.7c and XSim 2023.2 with the same counts. QuestaSim passed at 14.223525 ms with **395 ADXL362 frames, 538 PmodGYRO frames, 10 configuration writes, zero errors and zero warnings**. The simulation log is `out/sim/nexys_a7/questa.log`.

The bench instantiates the board top with a VIO stand-in, a 100 MHz clock and shortened startup and poll waits of 120 and 6,000 clocks. SPI rates, CS timing and the native engines are unchanged. Independent pin models delay MISO by 35 ns and 50 ns respectively. Checks cover mode 0 and mode 3, 1 and 5 MHz clocks, 200 ns CS setup and hold, continuous bursts, parked clocks, register commands, byte order, progress of the four-mode internal link, display pages and restart during a transaction.

A missing gyro must leave the accelerometer and internal link running. Restoring the gyro must trigger configuration. Corrupt accelerometer readback must clear its health indication and cause reconfiguration. Suppressing data-ready must stop its count and eventually clear freshness without disturbing the gyro.

The [implementation report](timing.md) covers the native example at 100 MHz. The separate 10 MHz slave result above is an RTL simulation point. The board project exercises the slave internally at 1 and 5 MHz. The [hardware report](validation.md) records the physical tests on 29 December 2026.

## MicroBlaze and C driver

On 28 December 2026 the system bench ran the MicroBlaze ELF against both AXI4-Lite wrappers in XSim 2023.2. The simulation finished at **3.1 ms**. The wire and mailbox checker passed **90 frames** across two boots. These counts are separate from the Questa totals. The first boot accounted for the following 50 frames.

| Phase | Frames | Observations |
| --- | ---: | --- |
| Internal matrix | 22 | Four words each way, modes 0–3 in both orders at 1 and 5 MHz with 8-bit words, plus 1, 7, 9, 16, 31 and 32 bits at 5 MHz |
| Recovery | 3 | Nineteen words through 16-word FIFOs, retained RX data and zero fill, W1C and masking, short slave word and paused master abort |
| Interrupt-driven transfer | 1 | Twelve full-duplex bytes, three ISR entries per endpoint and source masks `0x07` on each |
| Accelerometer | 10 | Mode 0, ID `AD1DF2`, readback `1302`, signed XYZ `(-16, 291, -128)` |
| Gyro | 12 | Mode 3, ID `D3`, readback `0F80`, signed XYZ `(4660, -292, -32767)` |
| Regular scan loop | 2 | One internal check per speed, link counter advanced to 24 |

The processor executed its C startup, accessed registers through SmartConnect and serviced AXI INTC. The testbench toggled SW2 after the first healthy scan. The checks include sensor clock isolation, chip selection, edge spacing, MOSI, MISO, internal output enable, response byte order and both published snapshots. The two health masks were `0x8F77` and `0xAF77`. The sensor models also run in the native bench. They model the SPI protocol and output delay, with data-ready asserted for each CPU scan. The [hardware runs](validation.md) used real data-ready flags and USB-JTAG. They did not measure pin delays.

### CPU reset

After the 5 MHz scan, the bench held CPU RESET low for 1 µs while leaving SW2 high. No BRAM content or sensor state was reloaded. The second boot passed 40 frames, comprising 22 matrix exchanges, three recovery checks, one interrupt transfer, six accelerometer and seven gyro commands and one regular link check. The firmware returned to 5 MHz with status `0xAF77`, sample counts of one per sensor and link count 23. Each IRQ handler again recorded three entries and source mask `0x07`.

MicroBlaze startup clears BSS on CPU reset. The mutable interrupt records now live in BSS, and the firmware assigns their port pointers on each boot. This prevents old completion flags, handler counts and RX positions from surviving a processor-only reset.

### Regression and negative cases

The first XSim run detected a mismatch on the first master-to-slave word. The AXI write data was correct while both FIFO payloads stayed zero. Replacing the directly sliced function call with explicit byte-lane assignments in the AXI register block fixed the simulated payload. The full seven-bench Questa regression passed again with 98.39% coverage. The native board simulation remained unchanged. The XSim checker also detected deliberately altered MOSI, a missing master interrupt trace and an incorrect signed snapshot in separate offline tests.

The driver tests passed with GCC 9.3.0 under C99 with warnings treated as errors. They use local registers for bounds, divider rounding, queue and interrupt masks, partial sends, timeout and overrun. Actual FIFO behavior is checked with the MicroBlaze system. Offline tests using simulated XSCT commands also covered target mismatch, firmware errors, counter wrap, stalled data, missing motion, reset during a snapshot and bad ID or configuration values.

Run `python build/axil.py --simulate` from the implementation project root. To repeat the independent comparison on the recorded VCD, run `python sim/check_microblaze.py`. See [reproduction](reproduction.md) for the host compiler command.

[Hardware validation](validation.md) · [Reproduction](reproduction.md) · [Overview](../README.md)
