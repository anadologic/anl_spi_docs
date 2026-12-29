# Native SPI interfaces

A **word** contains `word_bits_i` serial bits. A **frame** is one uninterrupted active-low chip-select interval and may contain many words. Every word transfers data in both directions. Send dummy bits to read, and ignore the received word when writing to a transmit-only device. The caller supplies commands, addresses and dummy words.

## Common signals

Both engines run on the rising edge of `clk`. Use a synchronous active-low `rstn` for at least one edge. Reset takes priority, clears staged data and pulses, and discards any partial frame. It returns RX data to zero. The master drives all selects high, SCLK low and MOSI low. The slave releases MISO.

| Signal | Direction | Meaning |
| --- | --- | --- |
| `clk`, `rstn` | In | System clock and synchronous reset |
| `mode_i[1:0]` | In | CPOL followed by CPHA, default `00` |
| `lsb_first_i` | In | 0 for MSB first, 1 for LSB first, default 0 |
| `word_bits_i` | In | 1 through `C_DATA_WIDTH`, defaults to the entire bus |
| `tx_data_i` | In | Right-aligned parallel word |
| `tx_valid_i` | In | Source offers a word |
| `tx_ready_o` | Out | Engine has space for a word |
| `rx_data_o` | Out | Last complete word, right-aligned and zero-extended |
| `rx_done_o` | Out | One clock per completed word, coincident with new RX data |
| `busy_o` | Out | Active master transaction or synchronized slave selection |
| `frame_end_o` | Out | One clock on master CS release or synchronized slave deselection |

`C_DATA_WIDTH` is a positive generic, default 8. Both parallel ports use this width. The AXI wrappers support up to 32 bits. Native data paths are parameterized independently of the AXI bus. The regression exercises active lengths 1 through 32.

A word transfers into the engine on a rising edge with both `tx_valid_i` and `tx_ready_o` high. Keep data and any final-word marker stable until accepted. A continuously high valid offers a new word on every ready edge. The one-word holding register allows prefetch during shifting. Capture RX data on every completion because the native interface has no receive backpressure.

| Mode | CPOL | CPHA | Idle SCLK | Sample | Launch |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | Low | Rising | Falling |
| 1 | 0 | 1 | Low | Falling | Rising |
| 2 | 1 | 0 | High | Falling | Rising |
| 3 | 1 | 1 | High | Rising | Falling |

The leading edge departs from CPOL. The trailing edge returns to CPOL. With CPHA 0, prime the first output bit before the leading edge. The first transmitted bit is bit 0 for LSB first or bit `word_bits_i - 1` for MSB first.

![Two four-bit words in mode 0 with one continuous chip select](images/timing.svg)

## Master

`anl_spi_master` uses clock enables. Its registered `sclk_o` is a serial output. Constrain the returning `miso_i` with respect to the external link timing.

| Generic | Default | Range or purpose |
| --- | --- | --- |
| `C_CLK_FREQ` | 100,000,000 | Positive system frequency in Hz |
| `C_DEFAULT_SCLK_HZ` | 1,000,000 | Positive reset target, at most half the system frequency |
| `C_NUM_CS` | 1 | Positive number of CS outputs |

| Signal | Direction | Behavior |
| --- | --- | --- |
| `clk_per_half_i[31:0]` | In | Unsigned system clocks per SCLK half period, 1 through 4,294,967,295 |
| `set_sclk_i` | In | Load the divider on a high clock edge. Zero divider writes are ignored. |
| `cs_index_i` | In | Index 0 through `C_NUM_CS - 1`, default 0 |
| `cs_setup_clks_i` | In | CS assertion to first leading edge, 1–65,535 clocks |
| `cs_hold_clks_i` | In | Last trailing edge to CS release, 1–65,535 clocks |
| `cs_high_clks_i` | In | Minimum inactive interval, 1–65,535 clocks |
| `tx_last_i` | In | 1 ends the frame after this word, default 1 |
| `abort_i` | In | Discard the pending word and finish at the next word boundary, default 0 |
| `sclk_o`, `mosi_o` | Out | Registered clock and serial data |
| `csn_o` | Out | Active-low vector. Only the selected index goes low. |
| `miso_i` | In | Serial return data, sampled on the selected edge |

The reset divider is `ceil(C_CLK_FREQ / (2 × C_DEFAULT_SCLK_HZ))`. For divider N, SCLK is `f_clk / (2 × N)` with equal high and low periods during continuous clocking. For example, at 100 MHz a divider of 5 produces 10 MHz, and 50 produces 1 MHz. These values describe generated edges. The usable rate also depends on I/O and peer timing.

### Transaction timing

1. On the first accepted word, the master captures mode, bit order, width, CS index, all three CS delays and the divider. A simultaneous nonzero divider write applies immediately. Later changes affect subsequent frames. The active word owns its data and last flag.
2. The master establishes CPOL with all selects high, then asserts CS one system clock later. All three CS counts default to one. Set them for the attached device.
3. The first leading edge follows after the setup count. For a word of B bits, the final trailing edge occurs `(2 × B - 1) × N` system clocks after its first leading edge. Both phases pulse `rx_done_o` at that final trailing edge.
4. With `tx_last_i = 0`, providing the next word by the final trailing edge keeps SCLK continuous. Otherwise SCLK pauses at CPOL with CS active. A new handshake resumes clocking after N clocks. There is no automatic timeout.
5. A final word starts the hold interval. CS release pulses `frame_end_o` and clears busy. Ready returns after the programmed high interval. A new handshake and the polarity preparation cycle precede the next assertion.

A master abort inhibits acceptance on that edge. It finishes any accepted active word, cancels lookahead and observes the CS hold time. During a pause it starts the hold interval immediately. Reset instead forces idle on its sampling edge. A peripheral that cannot tolerate SCLK pauses needs prequeued data.

## Slave timing

`anl_spi_slave` oversamples `sclk_i`, `csn_i` and `mosi_i` using matching synchronizers. `C_SYNC_STAGES` defaults to 2 and must be at least 2. The pins can be asynchronous to `clk`. Keep all parallel inputs synchronous, and configure the format before selection. Format is captured when synchronized CS goes low.

| Signal | Direction | Behavior |
| --- | --- | --- |
| `sclk_i`, `csn_i`, `mosi_i` | In | External serial clock, active-low select and input data |
| `miso_o` | Out | Serial return data |
| `miso_oe_o` | Out | Active-high pad enable. Raw CS high immediately gates it off. |
| `tx_underrun_o` | Out | One clock when a word begins without a prepared response. The slave shifts zeros and still receives. |
| `word_abort_o` | Out | One clock with frame end if deselection interrupted a word. No partial RX word is committed. |

Preload the first response before CS assertion. For CPHA 0, a valid response must already be staged when the slave sees selection or the trailing edge preceding the next word. A late word stays queued for the following opportunity. For CPHA 1, the response must be staged before the first leading edge is detected. The first leading edge consumes the staged word. A selection with zero clocks leaves it available.

The slave completes RX on the last sampling edge it detects. Deselecting after that sample preserves the word. Deselecting earlier discards the partial word and leaves the previous RX value intact. A response already started is consumed even if the master aborts. Keep CS inactive while resetting or reconfiguring the link, and wait for the peer to be ready before selecting it again.

At 100 MHz `clk` and two stages, the model verified 10 MHz SCLK, 50 ns high and low times, 50 ns CS setup, 25 ns CS hold and 50 ns between selections. These are tested simulation points. Extra synchronizer stages increase the delay before MISO changes. Budget detection, output delay, PCB delay and peer setup within the relevant half period and CS setup interval. A timing analysis and board measurement are required for hardware limits.

On a shared bus, drive the board pin from `miso_o` only while `miso_oe_o` is high. Release the pad to high impedance otherwise.

## Standalone FIFO

`anl_spi_fifo` defaults to `C_DATA_WIDTH = 8` and `C_DEPTH = 16`. Both generics are positive. `head_o` shows the oldest word or zero if empty, and `level_o` counts queued words. A push stores `data_i` when `push_i` and `ready_o` are high. A pop removes the old head when `pop_i` is high and the queue is nonempty.

A full queue can pop and push on the same clock. On an empty queue a simultaneous pop and push retains the arriving word. Synchronous reset or `flush_i` overrides both operations, irrespective of the combinational space indication.

[AXI4-Lite programming](axil.md) · [Test coverage](../reports/verification.md) · [Board results](../reports/validation.md)
