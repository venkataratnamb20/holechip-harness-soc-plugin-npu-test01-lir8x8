# ADR-0002: Host interface, register map, test access and pilot pins

- Status: Accepted
- Date: 2026-12-15
- Deciders: chief-architect (technical choice within the SRS; no scope, cost or schedule change)
- Stage: S3
- Related: REQ-IF-001, REQ-IF-002, REQ-IF-003, REQ-IF-004, REQ-IF-005, REQ-IF-006, REQ-IF-007, REQ-IF-008, REQ-IF-009, REQ-PERF-012, REQ-DBG-001, REQ-DBG-002, REQ-MEM-007, MR-005, RISK-010

## Context

LIR is sold as a drop-in for hosts built around the existing 8x8 sensors (MR-005). The reference part's open driver uses I2C address 0x69 and places its 64 pixels at register 0x80 [S4]. REQ-PERF-012 requires 132 bytes in at most 5 ms at 400 kHz [S1]. That is 1188 data bit-times, about 2.97 ms at 2.5 µs per bit [S2][S3]. The Tiny Tapeout digital tile offers 8 dedicated inputs, 8 dedicated outputs and 8 bidirectional pins plus clock and reset [S1]. The pilot also needs an SPI master to an external ADC and flash on two chip selects (REQ-IF-005, REQ-IF-006). The interface spec (LIR-PR-INTERFACES) left open the address values, the register offsets, production test access, the pin numbering and the SPI details.

## Options

| Option | Summary | For | Against | Evidence |
| --- | --- | --- | --- | --- |
| A | I2C target, 400 kHz Fast mode, 7-bit address with 2 pin-selected values, open-drain interrupt | Drop-in with the reference part and its drivers; 2 wires; readout 3.11 ms budgeted | Slowest of the options; no CRC | [S1][S3] |
| B | SPI target | Faster readout; simple logic | Not a drop-in; 4 wires; pilot SPI pins already used by the master. Rejected | [S1] |
| C | I3C target | Faster, in-band interrupt | Hosts of the 8x8 sensor class lack I3C controllers; larger logic. Rejected | judgement |
| D (do nothing) | Leave the choice to S4 | — | REQ-IF-001 is Must at 400 kHz; budget and spec sheet need a fixed interface. Rejected | [S1] |

For the register map, two layouts were weighed:

- **Frame at 0x00.** Simplest decoding. It breaks pixel-offset compatibility with the reference driver [S4].
- **Frame at 0x80 to 0xFF with the 4 result bytes at 0x7C to 0x7F (chosen).** It keeps the reference pixel offset, and one 132-byte read from 0x7C still returns results and frame together (REQ-PERF-012).

## Decision

Option A for pilot and production, with these interface details fixed now.

**I2C.**

- Target at up to 400 kHz with no clock stretching (REQ-IF-001 [S1], [A1]).
- Auto-incrementing 8-bit register pointer that wraps from 0xFF to 0x00 [A4].
- 7-bit address 0x69 with ADDR high and 0x68 with ADDR low (REQ-IF-009). 0x69 is the reference driver's address [S4]; 0x68 is taken as its alternate [A2].

**Register block map** (bit fields are fixed in S5 inside these blocks):

| Offsets | Block | Size |
| --- | --- | --- |
| 0x00 to 0x0F | Device identifier, revision, mode and control (result-only mode, raw-frame injection, sleep request, soft reset), interrupt enables and polarity | 16 bytes |
| 0x10 to 0x3F | Configuration: thresholds, 4 count zones, background adaptation rate, flash base address | 48 bytes |
| 0x40 to 0x5F | Status: frame counter, error flags, zone counts | 32 bytes |
| 0x60 to 0x7B | Reserved for later features (the 8x2 pilot block of ADR-0001 leaves room) | 28 bytes |
| 0x7C to 0x7F | Results: presence, count, alarm, hottest-pixel index | 4 bytes |
| 0x80 to 0xFF | Frame: 64 pixels × 2 bytes, low byte first, pixel 0 at 0x80, 16-bit signed with 0.25 °C LSB (ADR-0004). In raw-frame injection mode, writes to this window replace the ADC input (REQ-DBG-001) | 128 bytes |

The configuration and status blocks hold the 216 allocated bits within the 320-bit cap of REQ-MEM-007 [S5].

**Pilot pins** (Tiny Tapeout tile). This confirms the numbering in LIR-PR-INTERFACES as the fixed assignment:

| Pin | Signal |
| --- | --- |
| ui_in[0] | SCL |
| ui_in[1] | SPI MISO |
| ui_in[2] | ADDR select |
| ui_in[3] | Test mode |
| ui_in[4] to ui_in[7] | Spare |
| uo_out[0] | SPI SCLK |
| uo_out[1] | SPI MOSI |
| uo_out[2] | CS_ADC |
| uo_out[3] | CS_FLASH |
| uo_out[4] | INT |
| uo_out[5] | Frame-valid heartbeat |
| uo_out[6] | Presence |
| uo_out[7] | Alarm |
| uio[0] | SDA, open drain by output enable |
| uio[1] to uio[7] | Spare for bring-up probes |

The pilot uses 4 of 8 inputs, 8 of 8 outputs and 1 of 8 bidirectional pins, inside REQ-IF-007.

**Pilot SPI master.**

- SPI mode 0 (clock idles low, data sampled on the rising edge) [A3].
- Flash read uses the standard READ command 0x03 with a 24-bit address. This is the 32-bit command-and-address phase of the budget [S5][S6].
- The ADC part, its conversion frame (24 SPI clocks per pixel in the budget [S5]) and the flash part are chosen at the carrier-board design, within these constraints.

**Production test access.**

- One dedicated TEST pad. When it is high, scan-in, scan-out and scan clock move onto the ADDR, INT and SCL pads.
- One analog test-bus pad for front-end and reference trim.
- Both pads are inside the 74 pads of the budget's production area tree [S5].
- Functional debug stays on the I2C registers (raw-frame injection, status).

**Partner-die analog interface: left open.** The planning values are 66 bond pads at 75 µm pitch [S5]. Signal levels, the reference scheme and the bond-pad pitch are set when a raw-output thermopile die source exists (RISK-010). It is an open item for the production architecture (G3), not a budget row, because no source gives the numbers yet.

The deciding criteria are drop-in compatibility (MR-005) at a readout time with 1390 µs of headroom [S5], and a single 132-byte read for frame and results.

## Consequences

- Positive:
  - The host driver and example (REQ-SW-001) are reused across pilot and production, and the pixel offset matches the reference driver.
  - Raw-frame injection rides on the frame window.
  - Production test needs no extra functional pins.
- Negative and accepted trade-offs:
  - Readout is bound to Fast mode; a Fast-mode Plus option (1 MHz [S2]) is not budgeted.
  - 0x68 [A2] collides with common real-time-clock and motion-sensor parts on shared buses; hosts select 0x69 [S4] in that case.
  - The pilot SDA emulates open drain through the tile's output enable, so the board needs a pull-up.
- Follow-ups:
  - The interface spec records the addresses, block map, pin assignment, SPI mode, flash command and test pads, and keeps the partner-die interface as an open item.
  - The requirements engineer adds a [Prod] DBG row for production test access.
  - S5 fixes the bit fields.
- How to revisit:
  - A lead customer asking for SPI or I3C.
  - A host needing more than 2 sensors on one bus (REQ-IF-009 [S1]).
  - The reference datasheet showing different address values or pixel format [A2].

## Assumptions

- [A1] No clock stretching by the device; the register file answers within one SCL low phase.
- [A2] The reference part's alternate address is 0x68, and its pixel format is 12-bit signed with 0.25 °C per LSB, as commonly documented. To be confirmed against the Panasonic datasheet before S5. Partly confirmed on 2026-12-15, see the revision note below.
- [A3] SPI mode 0 is supported by the common SPI NOR flashes and SPI ADCs that the carrier design will pick from.

- [A4] An 8-bit pointer spans the 256-byte map above; wrap-around lets a host read from 0x7C through the frame in one transaction.

## Sources

- [S1] `docs/product-research/requirements/srs.md` (LIR-PR-SRS): REQ-IF-001, REQ-IF-007 (8 inputs, 8 outputs, 8 bidirectional), REQ-IF-009 (2 addresses), REQ-PERF-012 (132 bytes, 5 ms), MR-005 in its sources.
- [S2] NXP UM10204, I2C-bus specification Rev. 7.0, 2021-10-01: Fast mode up to 400 kbit/s, Fast-mode Plus up to 1 Mbit/s; 9 clocks per byte with acknowledge. https://www.nxp.com/docs/en/user-guide/UM10204.pdf
- [S3] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET): Host readout time trees, 3110 µs allocated of 5000 µs.
- [S4] Adafruit AMG88xx Arduino driver, `Adafruit_AMG88xx.h`, accessed 2026-12-15: `#define AMG88xx_ADDRESS (0x69)`; `AMG88xx_PIXEL_OFFSET = 0x80`. https://github.com/adafruit/Adafruit_AMG88xx/blob/master/Adafruit_AMG88xx.h
- [S5] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET): register-file tree (216 of 320 bits), Frame cycles assumption A8 (32-bit flash command and address, 24 SPI clocks per pixel), production pad count A16 (74 pads including TEST and analog test bus, 75 µm pitch), host readout headroom 1390 µs.
- [S6] JEDEC JESD216 serial flash discoverable parameters lists the 0x03 read instruction with 3-byte addressing as the basic read supported by SPI NOR flash; https://www.jedec.org/standards-documents/docs/jesd216b
- [S7] Panasonic Industry, "Infrared Array Sensor Grid-EYE, Surface Mount Type, AMG88xx (High performance type)", characteristics pages dated 10-Feb-23, https://industrial.panasonic.com/cdbs/www-data/pdf/ADI8000/ADI8000C66.pdf, accessed 2026-12-15, as verified in `docs/research/datasheet-verification-2026-12-15.md`: 7-bit address 1101000 (0x68) with AD_SELECT to GND and 1101001 (0x69) with AD_SELECT to VDD (p4); temperature output resolution 0.25 °C (p2); no register map.

## Revision notes

- 2026-12-15, ECO-001 (ADR-0006), chief-architect. Status stays Accepted; the decision is unchanged. [A2] is checked against the reference datasheet [S7]: the alternate address 0x68 (AD_SELECT to GND, with 0x69 for AD_SELECT to VDD) and the 0.25 °C LSB are confirmed. The 12-bit pixel width, the frame register 0x80 and the byte order are not stated in that datasheet, which has no register map, nor is the INT terminal's function; they still rest on the open driver [S4] and stay open under RISK-017 until the Panasonic reference specification is read (before S5). The "How to revisit" trigger on different address values has not fired.
