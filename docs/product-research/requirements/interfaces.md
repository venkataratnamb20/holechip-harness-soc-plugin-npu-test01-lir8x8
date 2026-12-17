# Interface specification: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-INTERFACES | 1.1 | Draft | 2026-12-15 | requirements-engineer |

**Product:** LIR, an eight-by-eight thermopile-array sensor SoC (kind SoC, not an NPU)
**Accountable:** chief-architect
**Inputs:** `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET), `docs/product-research/requirements/srs.md` (LIR-PR-SRS), ADR-0002 (host interface, register map, test access and pilot pins, Accepted), `docs/product-research/requirements/prd.md` (LIR-PR-PRD)

The device has no external DRAM or SRAM, so the memory-bandwidth tree is replaced by the budget's SPI traffic tree for the pilot flash and ADC links [S1].

## 1. Production interfaces

| Interface | Type | Standard | Width/lanes | Rate | Purpose | Req |
| --- | --- | --- | --- | --- | --- | --- |
| I2C target | Host | I2C-bus specification UM10204 Rev. 7.0, Fast mode [S4] | 2 wires (SCL, SDA); 7-bit address 0x69 (ADDR high) or 0x68 (ADDR low), 8-bit data, 8-bit auto-incrementing register pointer wrapping at 0xFF [S3]; no clock stretching | 400 kHz [S2] | Host reads 128 frame bytes and 4 result bytes and writes configuration; readout 5000 µs root, 3110 µs allocated for 132 bytes [S1] | REQ-IF-001, REQ-IF-003, REQ-IF-004, REQ-PERF-012 |
| I2C address select | IO | — | 1 pin (ADDR), 2 addresses: 0x69 high, 0x68 low [S3] | Static | Two sensors on one bus | REQ-IF-009 |
| Interrupt output | IO | — | 1 pin, open drain, polarity set by a register bit [S3] | Event-driven, within 1 frame period [S2] | Presence, count or alarm event; also wakes a sleeping host | REQ-IF-002 |
| Thermopile die channels | IO | — | 64 pixel channels and 1 die-temperature channel [S2]; 66 bond pads including a reference [S1] | 1.25 ms of conversion per channel, 80 ms for 64 pixels [S1] | Pixel and ambient readout from the partner die through the on-chip front end and 16-bit ADC | REQ-IF-008, REQ-IF-010, REQ-NUM-004 |
| On-chip oscillators | Clock | — | Main oscillator and wake oscillator, no external crystal [S2] | About 8 MHz main [S1] | Frame timing and the 0.1 s to 60 s wake timer | REQ-CLK-002, REQ-CLK-003 |
| Raw-frame injection and status | Debug | Registers over the I2C target | 128 bytes written in place of the ADC input; status holds a 16-bit frame counter and 8 error flags [S1] | At I2C rate, 400 kHz [S2] | Replay golden-model frames and check that frames flow | REQ-DBG-001, REQ-DBG-002 |
| Production test access | Debug | — | 1 TEST pad and 1 analog test-bus pad; scan-in, scan-out and scan clock on the ADDR, INT and SCL pads while TEST is high [S3] | Static | Production test and front-end and reference trim | REQ-DBG-003 |
| Result-only mode bit | IO | Register bit | 1 bit [S1] | Static | Frame registers read zero while set | REQ-SEC-001, REQ-SEC-002 |

## 2. Pilot tile interfaces

| Interface | Type | Standard | Width/lanes | Rate | Purpose | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Pilot I2C target | Host | I2C-bus specification UM10204 Rev. 7.0, Fast mode [S4] | 2 pins (SCL input, SDA bidirectional with output enable); 7-bit address 0x69 (ADDR high) or 0x68 (ADDR low), 8-bit data, 8-bit register pointer [S3] | 400 kHz [S2] | Same register map as production; needs a board pull-up on SDA [S3] | REQ-IF-001, REQ-IF-003, REQ-IF-004, REQ-PERF-012 |
| Pilot address select | IO | — | 1 input (ADDR), 2 addresses: 0x69 high, 0x68 low [S3] | Static | Two sensors on one bus | REQ-IF-009 |
| Pilot interrupt | IO | — | 1 output [S3] | Event-driven | Presence, count or alarm event | REQ-IF-002 |
| Pilot ADC link | IO | SPI mode 0 [S3] | 4 wires shared with the flash link: SCLK, MOSI, MISO and CS_ADC; 24 SPI clocks per pixel, 64 pixels per frame [S1] | 1 MHz minimum link; 15.36 kbit/s of traffic at 10 frames/s [S1] | External ADC reads 64 raw pixels per frame | REQ-IF-005 |
| Pilot flash link | Memory | SPI flash READ command 0x03 with a 24-bit address [S3][S8] | Shares SCLK, MOSI and MISO; CS_FLASH; 32-bit command and address, then 2048 data bits per frame [S1] | 1 MHz minimum link; 20.8 kbit/s of traffic at 10 frames/s [S1] | Streams 128 coefficients of 16 bits per frame; 24-bit flash base address register [S1] | REQ-IF-006, REQ-MEM-003 |
| Pilot clock and reset | Clock | Tiny Tapeout tile pins `clk` and `rst_n` [S5] | 2 pins | 10 MHz [S6] | Clock from the demo board and active-low reset | REQ-CLK-001 |
| Pilot status outputs | IO | — | 3 outputs: frame-valid heartbeat, presence, alarm [S3] | Static or frame-rate | Bring-up visibility and direct drive of a lamp or relay driver | REQ-DBG-002, REQ-IF-002, REQ-IF-007 |
| Pilot test input | Debug | — | 1 input, test mode [S3] | Static | Test mode select for bring-up | REQ-DBG-001 |

### Register map

Shared by pilot and production; the 8-bit pointer spans 256 bytes and wraps from 0xFF to 0x00, so one 132-byte read from 0x7C returns the 4 result bytes and the frame [S3].

| Offset | Content | Size |
| --- | --- | --- |
| 0x00 to 0x0F | Device identifier, revision, mode and control (result-only mode, raw-frame injection, sleep request, soft reset), interrupt enables and polarity | 16 bytes [S3] |
| 0x10 to 0x3F | Configuration: thresholds, 4 count zones, background adaptation rate, flash base address | 48 bytes [S3] |
| 0x40 to 0x5F | Status: frame counter, error flags, zone counts | 32 bytes [S3] |
| 0x60 to 0x7B | Reserved for later features | 28 bytes [S3] |
| 0x7C to 0x7F | Results: presence, count, alarm, hottest-pixel index | 4 bytes [S3] |
| 0x80 to 0xFF | Frame: 64 pixels of 16 bits, low byte first, pixel 0 at 0x80, signed with 0.25 °C per LSB; writes replace the ADC input in raw-frame injection mode | 128 bytes [S3] |

Pixel offset 0x80 and address 0x69 follow the open driver of the reference part [S7]. The reference datasheet confirms the address pair, 0x68 with AD_SELECT to GND and 0x69 with AD_SELECT to VDD, and the 0.25 °C output resolution [S9]. It has no register map, so the 12-bit pixel width, the frame register 0x80 and the byte order of the reference part still rest on the driver only and stay open (RISK-017).

### Pin map

| Pin kind | Pin | Signal | Used | Direction |
| --- | --- | --- | --- | --- |
| Dedicated input | ui_in[0] | SCL | Yes | In |
| Dedicated input | ui_in[1] | SPI MISO | Yes | In |
| Dedicated input | ui_in[2] | ADDR select | Yes | In |
| Dedicated input | ui_in[3] | Test mode | Yes | In |
| Dedicated input | ui_in[4] to ui_in[7] | Spare | No | In |
| Dedicated output | uo_out[0] | SPI SCLK | Yes | Out |
| Dedicated output | uo_out[1] | SPI MOSI | Yes | Out |
| Dedicated output | uo_out[2] | CS_ADC | Yes | Out |
| Dedicated output | uo_out[3] | CS_FLASH | Yes | Out |
| Dedicated output | uo_out[4] | INT | Yes | Out |
| Dedicated output | uo_out[5] | Frame-valid heartbeat | Yes | Out |
| Dedicated output | uo_out[6] | Presence | Yes | Out |
| Dedicated output | uo_out[7] | Alarm | Yes | Out |
| Bidirectional | uio[0] | SDA, open drain by output enable | Yes | In and out |
| Bidirectional | uio[1] to uio[7] | Spare for bring-up probes | No | In and out |

Count: 4 of 8 dedicated inputs, 8 of 8 dedicated outputs and 1 of 8 bidirectional pins used, plus `clk` and `rst_n` [S3][S5]; this is inside REQ-IF-007. The pin assignment is the fixed numbering of ADR-0002 [S3].

## 3. Electrical and timing notes

- Pad limits: the Tiny Tapeout sky130 pads allow 33 MHz output and 66 MHz input, 4 mA drive, 1.71 V to 5.5 V IO supply with 3.3 V on the demo board, and inputs are not 5 V tolerant [S5]. The pilot's fastest signals are the 10 MHz clock and the 1 MHz SPI clock [S6][S1], well below the limits; I2C at 400 kHz is slower still [S2].
- SPI traffic: 15.36 + 20.8 = 36.16 kbit/s against a 1 MHz minimum link, 500 kbit/s after the 50% margin of the budget [S1]; one bus serves both chip selects with room for retries.
- Readout: 3 address and pointer bytes then 132 data bytes at 9 bit-times each, 29 + 1188 bit-times at 2.5 µs, so 3.11 ms allocated of 5 ms [S1][S4].
- Production supply and IO level: 3.3 V ±10% [S2]; the I2C and interrupt pads are 3.3 V [S2].
- Reset and clock: the pilot reset is `rst_n`; production resets itself on power-up, reading its trims from OTP within the 10000 µs off-exit bound (`power-states.md`) [S1].

## 4. Open items

| Item | Owner | Due gate | Risk |
| --- | --- | --- | --- |
| Analog electrical interface to the partner thermopile die (pad pitch, signal levels, reference) has no budget row | chief-architect | G3 | RISK-010 |
| Reference part's 12-bit pixel width, frame register 0x80, byte order and INT pin function are not in the Panasonic Grid-EYE datasheet [S9]; confirm from the Panasonic reference specification before S5. Addresses 0x68 and 0x69 and the 0.25 °C LSB were confirmed on 2026-12-15 under ECO-001 | chief-architect | S5 | RISK-017 |
| ADC part and flash part are chosen at the carrier-board design | cad-engineer | G8 | RISK-008 |

Closed by ADR-0002 (Accepted): I2C addresses, register map, SPI mode 0, flash read command, production test pads and pilot pin numbering.

## Sources

- [S1] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET), read 2026-12-15: trees `SPI traffic (pilot)`, `Host readout time`, `Frame cycles (pilot)`, `Frame time (production)`, `Configuration and status registers (pilot)`, area tree pad count (74 pads), `Working storage`.
- [S2] `docs/product-research/requirements/srs.md` (LIR-PR-SRS), read 2026-12-15: REQ-IF-001 to REQ-IF-010, REQ-PERF-012, REQ-PWR-006, REQ-CLK-001 to REQ-CLK-003, REQ-DBG-001, REQ-DBG-002.
- [S3] `docs/decisions/ADR-0002-host-interface-and-pilot-pins.md` (ADR-0002, Accepted), read 2026-12-15: I2C target at 400 kHz, no clock stretching, addresses 0x69 and 0x68, register map, SPI mode 0, flash READ 0x03, test pads, pilot pin plan.
- [S4] NXP UM10204, "I2C-bus specification and user manual", Rev. 7.0, 2021-10-01: Fast mode up to 400 kbit/s; 9 clock cycles per byte including acknowledge. https://www.nxp.com/docs/en/user-guide/UM10204.pdf
- [S5] Tiny Tapeout GPIO specification, read 2026-12-15: 8 dedicated inputs, 8 dedicated outputs, 8 bidirectional pins, clk and rst_n; sky130 pad limits 33 MHz output, 66 MHz input, 4 mA, 1.71 V to 5.5 V IO supply, inputs not 5 V tolerant. https://tinytapeout.com/specs/gpio
- [S6] `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), read 2026-12-15: WL-15 10 MHz pilot clock.

- [S7] Adafruit AMG88xx Arduino driver, `Adafruit_AMG88xx.h`, accessed 2026-12-15 (as cited in ADR-0002): address 0x69, pixel offset 0x80. https://github.com/adafruit/Adafruit_AMG88xx/blob/master/Adafruit_AMG88xx.h
- [S8] JEDEC JESD216 serial flash discoverable parameters (as cited in ADR-0002): READ 0x03 with 3-byte addressing. https://www.jedec.org/standards-documents/docs/jesd216b
- [S9] Panasonic Industry, "Infrared Array Sensor Grid-EYE, Surface Mount Type, AMG88xx (High performance type)", characteristics pages dated 10-Feb-23, https://industrial.panasonic.com/cdbs/www-data/pdf/ADI8000/ADI8000C66.pdf, accessed 2026-12-15 (as verified in `docs/research/datasheet-verification-2026-12-15.md`): 7-bit address 1101000 (0x68) with AD_SELECT to GND and 1101001 (0x69) with AD_SELECT to VDD, p4; temperature output resolution 0.25 °C, p2; no register map; INT terminal without a described function.

## Assumptions

- [A1] The 12-bit pixel width, frame register 0x80 and byte order of the reference part follow ADR-0002 assumption A2 and the open driver [S7]; they are not in the reference datasheet [S9] and stay unconfirmed (RISK-017). The alternate address 0x68 and the 0.25 °C pixel LSB of the same assumption are now confirmed by [S9].

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | requirements-engineer | First draft from LIR-PR-PPA-BUDGET and ADR-0002: production and pilot interface tables, pilot pin map and pad limits |
| 0.2 | 2026-12-15 | requirements-engineer | ADR-0002 Accepted: addresses, register map, SPI mode 0, flash READ 0x03, production test pads and fixed pin numbering added; open items closed |
| 0.3 | 2026-12-15 | requirements-engineer | Review fix: address and pixel-format confirmation linked to RISK-017 |
| 1.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
| 1.1 | 2026-12-15 | chief-architect | ECO-001 (ADR-0006): reference-part addresses 0x68 and 0x69 and 0.25 °C LSB confirmed from the Panasonic datasheet [S9]; open item narrowed to the 12-bit width, register 0x80, byte order and INT function (RISK-017); [A1] revised. No interface value changed |
