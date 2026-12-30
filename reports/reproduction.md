# Reproducing the SPI results

Version 1.0.1 leaves every RTL, driver, firmware, constraint and board design file of v1.0.0 unchanged. It adds the [checks below](#v101-package-checks). The FPGA images were not rebuilt for v1.0.1.

The board measurements use the v1.0.0 images listed below, built on 28 December 2026. The board runs and independent simulation checks took place on 29 December 2026. The build commands require the implementation project. The [CSV](nexys_a7_20261229.csv) can be checked using the documentation alone.

## Start with the release

The commercial archive contains the implementation and the documentation. Compare its SHA-256 with the checksum delivered separately. On a clean extraction, run `python -I -B verify_package.py --strict` with Python 3.9 or later to verify 78 supplied files. The standard check omits the extra-file test so that it still works after simulation. The public documentation ZIP contains the guides, diagrams, photograph and results.

## Input fingerprints

For each group, sort the tracked file paths relative to the implementation root, using forward slashes and ordinal order. For each file, feed the UTF-8 path, one zero byte and file bytes with CRLF converted to LF into a single SHA-256 digest.

| Input group | Files | SHA-256 |
| --- | ---: | --- |
| `rtl` | 7 | `40f0c04f2dcda5f5d48eb5d2da3be5c2312e5714627c39b6e95bd8a3fb771cb3` |
| `rtl`, `sim`, `tb` | 24 | `2f785d6c1126d0cab5555cc4161b051ca7ee4855663fc359bf4d25e27096ff82` |
| `build`, `examples`, `rtl`, `sim`, `sw`, `tb` | 47 | `74864cacd1969ec6787617f5af87fcbec63e3cc40aa1a92a50300745a1fd622d` |
| `ip` | 14 | `57fdb04aa23f58aaf0ab93ded12b54d77b15b57e5e7c960b8d0fbfbcd606ae69` |

The `rtl` digest is the same as in v1.0.0. The 47 inputs include the board guides and host tools. The XSCT selector targets the processor explicitly. The scripts support stationary tests and standalone firmware startup. These host changes leave the hardware and firmware images unchanged.

## v1.0.1 package checks

Run on 30 December 2026 with QuestaSim 10.7c, Vivado 2023.2, GCC 9.3.0 and Python 3.13.5 on the development PC, from a fresh extraction of the customer ZIP.

| Check | Result |
| --- | --- |
| File integrity | All 78 listed files matched the manifest. |
| Quick, full and native board Questa profiles | Passed with zero errors and warnings. Merged code coverage by file was 98.39%, with the same summary report as v1.0.0. |
| Full Vivado XSim regression and native board bench | Passed with the same test counts as Questa. |
| Fault detection | All seven forced signals stopped at the expected assertions. The benches also rejected nine RTL copies, each with one injected fault. See the [verification report](verification.md#seeds-and-negative-checks). |
| C driver | The register tests and both documented examples compiled with warnings treated as errors, and the tests passed. |

### IP Catalog packages

Each IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. Both catalog entries were instantiated and synthesized out of context for one part in each listed family, with 8-bit words, 16-word FIFOs, one chip select and a 12-bit address.

| Family | Part | Master LUTs / FFs | Master slack | Slave LUTs / FFs | Slave slack |
| --- | --- | ---: | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 709 / 421 | +4.140 ns | 404 / 289 | +4.413 ns |
| Spartan-7 | `xc7s50csga324-1` | 709 / 421 | +3.776 ns | 404 / 289 | +4.217 ns |
| Kintex-7 | `xc7k70tfbv676-1` | 709 / 421 | +5.907 ns | 404 / 289 | +6.039 ns |
| Virtex-7 | `xc7vx485tffg1157-1` | 709 / 421 | +6.026 ns | 404 / 289 | +6.151 ns |
| Zynq-7000 | `xc7z020clg484-1` | 709 / 421 | +3.625 ns | 404 / 289 | +4.068 ns |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 701 / 421 | +6.983 ns | 392 / 288 | +6.974 ns |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 701 / 421 | +8.157 ns | 392 / 288 | +8.232 ns |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 701 / 421 | +7.922 ns | 392 / 288 | +7.996 ns |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 701 / 421 | +7.922 ns | 392 / 288 | +7.996 ns |

Slack is the post-synthesis setup estimate at 100 MHz for the peripheral alone. These are not routed results and make no claim about hardware behavior. Only the Artix-7 design ran on a board, using the same VHDL as module references.

The MicroBlaze example was also assembled with both catalog IPs in place of the module references. The block design validated, and the unchanged v1.0.0 firmware ran on it in Vivado XSim. The trace checker verified 90 frames across two boots, matching v1.0.0. This is a behavioral simulation. The supplied board example still uses module references.

## Simulation and software

From a clean extraction, run the following with QuestaSim 10.7c, Vivado 2023.2 and GCC 9.3.0 on PATH.

```powershell
vsim -c -do "do sim/run.do quick"
vsim -c -do "do sim/run.do full"
vsim -c -do "do sim/nexys_a7.do"
vivado -mode batch -source sim/xsim.tcl
gcc -std=c99 -Wall -Wextra -Werror -pedantic -Isw/include sw/src/anl_spi.c sw/test/test_driver.c -o test_driver.exe
.\test_driver.exe
```

Quick, full and native board simulation in Questa returned exit code 0 with zero errors and warnings. The native bench counted 395 ADXL362 frames, 538 gyro frames and ten configuration writes. The XSim script ended with `SPI XSIM PASS profile=full`. The C register tests passed. The merged coverage summary matched v1.0.0 byte for byte. The detailed report differs only through the one bus write added to each AXI4-Lite wrapper case.

| Full-profile report | SHA-256 |
| --- | --- |
| `coverage.txt` | `8d1f4383de4d2f16be6e460839e80896a01f7402a0785f62f730bbbac91732b2` |
| `coverage_details.txt` | `7afa1fa9b62ee0ee88171ccceff6dca7c34cd2dc30ff45de9f589c7decc726e9` |

The package tests replayed three native captures through the Tcl reader and four AXI captures through the Python validator. They rejected seven deliberately corrupted measurement sets.

## Hardware builds

Use a short, writable project path on Windows with Vivado and Vitis 2023.2 and Python 3. The target is `xc7a100tcsg324-1` at 100 MHz. From the implementation root, generate the native design first, then the MicroBlaze system. Close generated projects before rebuilding.

```powershell
New-Item -ItemType Directory -Force out/build | Out-Null
Push-Location out/build
try {
    & 'C:\Xilinx\Vivado\2023.2\bin\vivado.bat' -mode batch -notrace -source ../../build/nexys_a7.tcl
    if ($LASTEXITCODE -ne 0) { throw 'Native build failed' }
} finally { Pop-Location }
python build/axil.py --simulate
```

Check [routed timing](timing.md), [utilization](utilization.md), pin locations and the two simulated CPU boots. The native build produces a matched bitstream and VIO probe file. The processor build exports an XSA, compiles the standalone application and inserts the firmware into a separate boot bitstream. Rebuilding can change hashes through timestamps or implementation differences.

## Independent rebuild

On 29 December 2026, a fresh build directory on the same workstation started with only the 45 input files of v1.0.0. Every input matched the copy in the v1.0.0 customer archive byte for byte. Vivado regenerated the projects and bitstreams. Vitis regenerated the platform, board support package and firmware. No build products or simulator libraries were copied from the board runs.

| Build at 100 MHz | Setup / hold slack | LUTs / FFs | Smallest sensor path slack |
| --- | --- | --- | --- |
| Native, board test | +1.169 / +0.033 ns | 1,784 / 2,833 | +1.169 ns |
| Native, clean build | +1.169 / +0.033 ns | 1,784 / 2,833 | +1.169 ns |
| AXI, board test | +0.622 / +0.038 ns | 4,682 / 3,964 | +1.394 ns |
| AXI, clean build | +0.245 / +0.033 ns | 4,679 / 3,964 | +1.004 ns |

The native configuration payload and LTX file matched the originals. The two MicroBlaze implementations differ in placement and routing. The rebuilt AXI master used 836 LUTs and 525 flip-flops. The slave used 565 LUTs and 403 flip-flops. All 7,884 routable nets completed routing with zero errors. The implementation retained two LUTAR-1 and one TIMING-9 methodology warnings. The CDC report with waivers disabled listed 15 informational entries.

The ELF files differ, but `mb-objcopy -O binary` produced identical 13,736-byte firmware images. All four C and header files imported by Vitis matched the archived inputs. The pin assignments and standards matched across all 45 native and 27 AXI ports. Both image sets passed the offline host checks.

XSim ran the new ELF in the regenerated MicroBlaze system. The checker decoded 50 frames from cold boot and 40 following CPU RESET. It verified signed sensor data at 1 and 5 MHz, three interrupt entries per port per boot and masks of `0x07`. Vivado warned about the Windows IP cache path length and stale module references in the simulation copy. Elaboration and the 3.1 ms simulation completed. Use a short extraction path.

Only the original images were used for the [physical measurements](validation.md). The datasheet, [timing](timing.md) and [resource counts](utilization.md) describe that original build.

| Rebuilt artifact | SHA-256 |
| --- | --- |
| Native BIT | `35efd6c89228d738499b1fc7ab5195a72a381dbdfbbba73eea26c09179bd77e1` |
| Native LTX | `afaf79e0df0e23596feb3eab6c3fbfe86ba4bbaf3512621d2e1d3f0f09a7f35c` |
| AXI base BIT | `d9064e9e06339c81372a7db8cd4cc7c25628c4ee27e2de82b8da5029e96c7c2b` |
| MicroBlaze ELF | `854fbfa2d3ed3fc6c187f1818f6716127ec94ec009c186625c6e9bf488bec3c8` |
| AXI boot BIT | `76e697e6d7810ce349e15431e1d1845a7acbf7dd6b62f0a1a00ffa51a0437d4d` |
| AXI platform XSA | `309baca3e17f5813c80696b4493d62b316f19b269c988920d8b5e054ee753756` |
| Both firmware load images | `8add3d95895993546ee842c0440144af13edb4f758f8877ce40748985f962a4e` |

## Image identification

The table below identifies the original board runs and the published evidence.

| Artifact | SHA-256 |
| --- | --- |
| Native BIT | `61aea7965f16c73e4b73e5713d1db0ac986888db874af0172640b1fb03a8c272` |
| Native LTX | `afaf79e0df0e23596feb3eab6c3fbfe86ba4bbaf3512621d2e1d3f0f09a7f35c` |
| AXI base BIT | `2a908028ad85ec375bc0ef0f462d05da3ea4bc5a79ae1973f37dbe6e42b03553` |
| MicroBlaze ELF | `09b627674e82552add46d78d9260e1f580705161e9753c277220c590aece86c0` |
| AXI boot BIT | `0d51cb6064b375ed5c030bcc37266ded648b7c11655913d6435f9f9b92f74aaf` |
| AXI platform XSA | `932d61b410130cf212e3fa6a7e1dcaedcf2d28b89c01a0f5025b2c5006c1c993` |
| [Board photograph](../docs/images/nexys-a7.jpeg) | `c065551dd244a8b39c483f2d6488f5c459196042da2adecddb7a151327abfd78` |
| [Measurements, LF endings](nexys_a7_20261229.csv) | `9b0ade94c6381e4c70ff98772e2ac5670dda1848c44c5ecebe82d4ebe9f47ff0` |

## Repeat the board tests

With power off, fit the PmodGYRO SPI header J1 to JD, aligning pin 1 with JD1. Leave J2 disconnected. Use the onboard ADXL362. Connect the USB-JTAG port, leave SW2 through SW0 down and release CPU RESET. Attach only the intended 100T board. Close other debug sessions. These commands replace the volatile FPGA configuration and leave flash unchanged.

```powershell
powershell.exe -NoProfile -ExecutionPolicy RemoteSigned -File .\examples\nexys_a7\test\validate.ps1 -Program
python examples/nexys_a7_axil/test/validate_axil.py --sensors
python examples/nexys_a7_axil/test/validate_axil.py --sensors --standalone --stationary
```

Gently tilt and rotate the board throughout both speed windows for each of the first two commands. Check for `SPI BOARD PASS (motion)` and `SPI AXIL BOARD PASS`. A stationary run skips the span requirement only. Use `-Stationary` for the native runner or `--stationary` with the AXI sensor test. The third command checks automatic startup from block RAM. For the two offline image checks, run the first two scripts without their programming options.

Keep the original timestamped runs under `out/test`. Native VIO records the error count and checks reset before each speed. The AXI host reads one coherent snapshot at a time using the mailbox at `0xC0000000`. Preserve the boot results and sample CSV alongside each run.

## Audit the published measurements

1. Read the [column definitions](validation.md#reading-the-csv). Group the 700 rows into 14 windows of 50. Verify the IDs, configuration and masked status on each row, then check all 49 counter steps per window.
2. For each axis, compute its range within a window. Apply the motion thresholds only to `native_motion`, `axi_attempt` and `axi_motion`. The only failed window is `axi_attempt` at 5 MHz.
3. For the two successful motion runs, sum each counter's increments within each window. The totals should be 3,721 accelerometer updates, 4,260 gyro updates and 9,053 internal exchanges.
4. Check each AXI run's boot fields once. Expect 22 frames, IRQ masks `07` and three handler calls per port. The repeated values are one boot record per run.

[Hardware validation](validation.md) · [Overview](../README.md)
