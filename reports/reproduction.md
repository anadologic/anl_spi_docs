# Reproducing the SPI results

The board measurements use the images listed below, built on 28 December 2026. The board runs and an independent simulation check took place on 29 December 2026. The build commands require the implementation project. The [CSV](nexys_a7_20261229.csv) can be checked using this public repository alone.

## Input fingerprints

For each group, sort the tracked file paths relative to the implementation root, using forward slashes and ordinal order. For each file, feed the UTF-8 path, one zero byte and file bytes with CRLF converted to LF into a single SHA-256 digest.

| Input group | Files | SHA-256 |
| --- | ---: | --- |
| `rtl` | 7 | `40f0c04f2dcda5f5d48eb5d2da3be5c2312e5714627c39b6e95bd8a3fb771cb3` |
| `rtl`, `sim`, `tb` | 23 | `1c36fe49a4949b6d7d898ce6407900f7b9f919897be5470aa413fd058edab419` |
| `build`, `examples`, `rtl`, `sim`, `sw`, `tb` | 45 | `8d94a36abacafa28aeeb07ab4297bac394bd1ce981091737718e8b4a9de52667` |

The last row describes the final input set including updated host tools and board guides. During the session, the XSCT selector was narrowed to the processor, error reporting was improved and options were added for stationary and standalone tests. These host edits left the tested hardware and firmware images unchanged.

## Simulation and software

A separate directory on the same Windows machine contained copies of all 45 files, checked against the original inputs. It started with no generated projects or simulator libraries. In that directory, run the following with QuestaSim 10.7c and GCC 9.3.0 on PATH.

```powershell
vsim -c -do "do sim/run.do quick"
vsim -c -do "do sim/run.do full"
vsim -c -do "do sim/nexys_a7.do"
gcc -std=c99 -Wall -Wextra -Werror -pedantic -Isw/include sw/src/anl_spi.c sw/test/test_driver.c -o test_driver.exe
.\test_driver.exe
```

Quick, full and native board simulation returned exit code 0 with zero errors and warnings. The native bench counted 395 ADXL362 frames, 538 gyro frames and ten configuration writes. The C register tests passed. Both merged coverage reports matched the original files byte for byte.

| Full-profile report | SHA-256 |
| --- | --- |
| `coverage.txt` | `8d1f4383de4d2f16be6e460839e80896a01f7402a0785f62f730bbbac91732b2` |
| `coverage_details.txt` | `a72468258bd2777d58e9e1ff875740ec1a3e8c4eb2bcc8f6f8b1c622569bae6a` |

The existing MicroBlaze VCD also passed a fresh `python sim/check_microblaze.py` comparison, with 50 frames at cold boot and 40 after CPU RESET. The independent check repeated simulation and host-side comparisons. It used the previously routed images for the physical tests. See [verification](verification.md) for detailed coverage and injected faults.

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

## Image identification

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
