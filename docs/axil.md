# AXI4-Lite SPI programming guide

The [MicroBlaze example](../reports/validation.md) uses the same register map for its master and slave. See [C99 driver](#c99-driver) for the software interface.

Use `anl_spi_master_axil` for a clock-generating controller or `anl_spi_slave_axil` for an externally clocked peripheral. Each has a 32-bit AXI4-Lite slave interface, an active-high level `irq_o`, and its [native SPI pins](native.md). The SPI slave still exposes separate MISO data and output enable.

Both use rising-edge `s_axi_aclk` and synchronous active-low `s_axi_aresetn`. Hold reset low for at least one clock. Reset disables the engine, clears queues and sticky events, and cancels outstanding AXI responses.

| Generic | Default | Values |
| --- | --- | --- |
| `C_DATA_WIDTH` | 8 | 1–32 SPI bits per parallel word |
| `C_TX_FIFO_DEPTH`, `C_RX_FIFO_DEPTH` | 16 each | Independently 1–65,535 words |
| `C_S_AXI_ADDR_WIDTH` | 6 | 6–32 local byte address bits |
| `C_S_AXI_DATA_WIDTH` | 32 | 32 only |
| `C_CLK_FREQ`, `C_DEFAULT_SCLK_HZ` | 100 MHz, 1 MHz | Master only. Set to the AXI clock and desired reset SCLK. |
| `C_NUM_CS` | 1 | Master only, positive number of selects |
| `C_SYNC_STAGES` | 2 | Slave only, minimum 2 |

## Vivado IP Catalog

The customer package includes both peripherals in its `ip/` folder as `anadologic.com:ip:anl_spi_master_axil:1.0` and `anadologic.com:ip:anl_spi_slave_axil:1.0`. Add that folder as an IP repository in Vivado. The configuration dialogs set the generics above, except the address and data widths, which are fixed at 12 and 32 bits. The master dialog accepts up to 64 chip selects. `C_CLK_FREQ` does not follow the connected clock, so enter the actual `s_axi_aclk` rate. Accesses in the 4 KiB page beyond the register map return `SLVERR`.

## Register map

Offsets are bytes. Values below assume default generics. Reserved read bits return zero. Reserved write bits are ignored. The SPI slave rejects accesses to master-only registers.

| Offset | Register | Access | Reset | Function |
| --- | --- | --- | --- | --- |
| `0x00` | CONTROL | RW | `0x0700` | Enable, mode, bit order and active word length |
| `0x04` | STATUS | RO | `0x05` | Queue flags and native engine status |
| `0x08` | CLK_PER_HALF | RW | 50 | Master only. Unsigned clocks per SCLK half period. A zero result retains the previous value. |
| `0x0C` | TX_DATA | WO | — | Enqueue a continuation word for the master or one response word for the slave |
| `0x10` | RX_DATA | RO | 0 | Pop the oldest received word, zero if empty |
| `0x14` | FIFO_LEVEL | RO | 0 | TX count in [31:16], RX count in [15:0] |
| `0x18` | FIFO_THRESHOLD | RW | `0x00080001` | TX low watermark in [31:16], RX high watermark in [15:0] |
| `0x1C` | FIFO_COMMAND | WO | — | Bit 0 flush TX, 1 flush RX, 2 master abort and flush TX |
| `0x20` | IRQ_ENABLE | RW | 0 | Source enables |
| `0x24` | IRQ_STATUS | RO | `0x02` | Raw conditions and sticky events, including masked events |
| `0x28` | IRQ_CLEAR | WO | — | Write ones to clear selected sticky bits |
| `0x2C` | IRQ_PENDING | RO | 0 | IRQ_STATUS AND IRQ_ENABLE |
| `0x30` | TX_LAST | WO | — | Master only. Enqueue the final or only word of a frame. |
| `0x34` | CS_INDEX | RW | 0 | Master only. Zero-based index below `C_NUM_CS` |
| `0x38` | CS_SETUP_HOLD | RW | `0x00010001` | Master only. Hold clocks in [31:16], setup clocks in [15:0], both nonzero |
| `0x3C` | CS_HIGH | RW | 1 | Master only. Minimum CS inactive clocks in [15:0], nonzero |

### CONTROL and STATUS

| CONTROL bits | Meaning |
| --- | --- |
| 0 | Enable the wire engine |
| 1 | CPHA |
| 2 | CPOL |
| 3 | LSB first when set |
| 12:8 | Word length minus one. Reset to `C_DATA_WIDTH - 1`. |

For example, `0x0701` enables eight-bit mode 0 and `0x0707` enables eight-bit mode 3, both MSB first. The active word length cannot exceed the synthesized parallel width.

| STATUS bit | Meaning when high |
| --- | --- |
| 0 | TX FIFO empty |
| 1 | TX FIFO full |
| 2 | RX FIFO empty |
| 3 | RX FIFO full |
| 4 | Master transaction busy or slave selected after synchronization |
| 5 | Native engine can accept another transmit word |

Use STATUS bit 2 or FIFO_LEVEL before reading RX_DATA. All 32 bits of a received word can be payload. A zero result alone cannot indicate emptiness. Counts exclude words already moved into the engine. In particular, the slave can have a staged response while the TX FIFO is empty.

### Transfers and recovery

- **Master.** Each TX entry carries a private final-word flag selected by its write address. Queue a complete short frame while disabled, then enable. A queue ending in TX_DATA pauses SCLK with CS asserted until more data arrives or software issues abort. The frame-end event indicates actual CS release. The engine captures the register settings on the first word handshake. Configure while idle to avoid launching between related writes.
- **Slave.** Preload TX_DATA and enable before the external master selects the device. Allow time for a response to transfer into the staging register. A missing response sends zeros and flags underrun. The external master determines how many words arrive.
- **Disable.** A valid disable takes priority over a new launch. The master finishes the current word and abandons native lookahead. The slave resets its serial engine, including its staged response, and releases MISO. Queued FIFO words survive. Disable between frames for lossless reconfiguration.
- **Flush.** FIFO flushes affect only entries still in that FIFO. An RX flush also discards an arrival on the flush edge. An already issued AXI read keeps its snapshot. To cancel a master transaction and discard both queued and prefetched words, write `0x04` to FIFO_COMMAND. The active word completes. To discard all staged slave responses, disable and flush TX with CS inactive.
- **Flow control.** RX cannot stop the peer. Drain the FIFO in time or the newest word is dropped and the overrun event is set. For a master burst, include command and dummy words in the expected RX count. The supervisor must track frame lengths if several frames accumulate. Sticky status records occurrence, not an event count.

### Interrupts

`irq_o` is high whenever IRQ_PENDING is nonzero. The reset TX watermark is half the TX depth rounded down, and the reset RX watermark is one. Legal TX thresholds are 0 through depth minus one and legal RX thresholds are 1 through depth.

| Bit | Mask | Condition | Acknowledge |
| --- | --- | --- | --- |
| 0 | `0x01` | RX level at or above threshold | Drain below threshold |
| 1 | `0x02` | TX level at or below threshold | Refill or mask |
| 2 | `0x04` | CS released, including aborted frames | Write one to clear |
| 3 | `0x08` | RX overflow | Write one to clear |
| 4 | `0x10` | Slave TX underrun | Write one to clear |
| 5 | `0x20` | Slave deselected mid-word | Write one to clear |

Masking preserves sticky events. New hardware events win over a simultaneous software clear. Bits 4 and 5 read zero on the master. Reading status has no side effects.

## AXI transaction rules

The shared register interface supports one outstanding read and one outstanding write independently. It accepts AW and W in either order or together, committing once on the clock after both have arrived. PROT is accepted and ignored. R and B responses remain stable until accepted.

A read snapshots the pre-update state on its AR handshake. Reading RX_DATA pops once on this edge. A simultaneous pop makes space in a full queue. An empty read on the arrival edge returns zero and leaves the arriving word queued.

WSTRB merges enabled byte lanes for RW registers. TX writes zero unstrobed bytes and enqueue only if at least one lane overlaps the synthesized SPI width. Only lane 0 issues FIFO commands, acknowledges events or changes IRQ_ENABLE. Successful accesses return OKAY. Unsupported, misaligned, out-of-range or wrong-direction accesses return SLVERR, with zero on failed reads. Invalid lengths, CS settings, watermark pairs and writes to a full TX FIFO without a concurrent pop also return SLVERR without changing the targeted setting or queue.

## Example three-word exchange

For a 100 MHz master and a peer supporting 5 MHz mode 0, use these steps from reset. Bound all software polling loops.

1. Write `0x0700` to CONTROL, `10` to CLK_PER_HALF, `0x0003000C` to CS_SETUP_HOLD and `6` to CS_HIGH. This gives 120 ns setup, 30 ns hold and at least 60 ns deselection.
2. Write `0x12` and `0x34` to TX_DATA, then `0x56` to TX_LAST. Clear previous events with `0x0C` at IRQ_CLEAR.
3. Write `0x0701` to CONTROL. Poll IRQ_STATUS bit 2 or enable that interrupt.
4. Check the overrun flag, verify that the RX count is three, read RX_DATA three times and acknowledge bit 2.

When testing with the SPI slave wrapper, preload three response words there and enable it before step 3. The slave's RX FIFO should then contain `12 34 56` in hexadecimal.

## C99 driver

Map each register bank as uncached, ordered device memory. Serialize access from the application and interrupt handler. Supply any memory barriers your target requires. The portable driver has no sensor dependencies and allocates no dynamic memory.

| Operation | API | Usage |
| --- | --- | --- |
| Bind the hardware | `anl_spi_init` | Pass the base, fabric frequency, synthesized word width, CS count and both FIFO depths. A zero CS count selects a slave. This call performs no I/O. |
| Set up a frame | `anl_spi_set_format`, `anl_spi_set_master` | Configure while disabled and idle. CS delays count fabric clocks. |
| Poll a master | `anl_spi_transfer` | Start disabled, empty and idle with all IRQs masked. The budget counts polls. A null TX buffer sends zeros. A null RX buffer discards input. |
| Service either FIFO | `anl_spi_send`, `anl_spi_receive` | Count right-aligned 32-bit words. Advance by the number accepted. Only the last accepted word of a complete master request can close a frame. |
| Service interrupts | `anl_spi_set_threshold`, `anl_spi_irq_enable`, `anl_spi_irq_disable`, `anl_spi_irq_clear` | Manage each watermark by servicing its FIFO or masking that source. Acknowledge sticky events separately. |
| Recover | `anl_spi_abort`, `anl_spi_enable`, `anl_spi_flush` | A polled timeout or overrun requests master abort. Wait for idle and flush stale RX data before reuse. |

The board example maps the master at `0x44A00000` and slave at `0x44A10000`. Each uses a 4 KiB aperture with 12 local address bits, 32-bit maximum word width and two 16-word FIFOs. Set these parameters to match your own build.

[Native interfaces](native.md) · [Validation results](../reports/validation.md) · [Reproduction](../reports/reproduction.md)
