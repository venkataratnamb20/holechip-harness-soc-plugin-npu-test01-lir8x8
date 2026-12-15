# LIR target specification

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-TARGET-SPEC-SHEET | 1.0 | Approved | 2026-12-15 | chief-architect |

**Product:** LIR, an eight-by-eight thermopile-array sensor SoC with on-sensor presence, people count and overheat answers (kind SoC, not an NPU)
**Revision:** 0.2
**Date:** 2026-12-15
**Status:** Target
**Derived from:** `docs/product-research/requirements/srs.md` (LIR-PR-SRS), `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET), `docs/product-research/requirements/power-states.md` (LIR-PR-POWER-STATES), `docs/product-research/requirements/interfaces.md` (LIR-PR-INTERFACES), `docs/product-research/competition/scorecard.md` (LIR-PR-SCORECARD), `docs/product-research/competition/benchmarks.md` (LIR-PR-BENCHMARKS), ADR-0001 to ADR-0004
**Sign-off:** chief-architect, 2026-12-15. Every value checked against its SRS row, budget root, power-state row or interface row. No new numbers are introduced here.

> Target specification: every value is a design target traced to a `REQ-` ID, not a measured limit. It becomes a preliminary datasheet only after silicon characterization (S15). Production rows (SPEC-001 to SPEC-499) describe the two-die module of the deferred commercial track. Pilot rows (SPEC-501 to SPEC-999) describe the digital-only Tiny Tapeout die. The two scopes are never mixed.

## 1. Key features

- **Answers, not just frames:** presence (at least 95% detection, at most 1 s latency), people count 0 to 5 (at least 90% exact) and overheat alarm (at most 1 s) are computed on the sensor at 10 frames/s [S1] (SPEC-001 to SPEC-004, SPEC-006). This is the scorecard lead: 8 against at most 6 [S6].
- **Result-only privacy mode:** frame registers read zero while results stay readable, and the mode survives sleep [S1] (SPEC-041, SPEC-042).
- **Drop-in host interface:** I2C target at 400 kHz, addresses 0x69 or 0x68, frame at the reference part's pixel offset 0x80, and 132 bytes of frame plus results read in at most 5 ms [S1][S4] (SPEC-018 to SPEC-021).
- **Battery-node power:** at most 5 mW active, 20 µW sleep and 0.6 mW average at 1 frame/s, sensor die excluded [S1][S3] (SPEC-026 to SPEC-029).
- **Measurement parity with the 8x8 reference:** ±2.5 °C over 0 to 80 °C and NETD at most 0.25 K at 10 frames/s [S1] (SPEC-008, SPEC-009).
- **Open, auditable pipeline:** Apache-2.0 RTL and a released Python golden model; the pilot die proves the pipeline bit-exact on 1000 recorded frames [S1] (SPEC-048, SPEC-050, SPEC-508).
- **Pilot on Tiny Tapeout Sky130:** TTSKY27a, an 8x2 block of 16 tiles in 1 slot, with the sensor, ADC and flash on a carrier board [S1][S2] (SPEC-501 to SPEC-534).

## 2. Block diagram

Production device at the level of the PPA budget's blocks; the pilot has the same digital blocks, with the front end, ADC and OTP replaced by SPI links to carrier-board parts.

```mermaid
flowchart LR
  DIE["Partner thermopile die (64 pixels + die temperature)"] --> AFE["Analog front end: mux, chopper LNA, PGA"]
  AFE --> ADC["16-bit ADC"]
  ADC --> CAL["Calibration datapath (16-bit fixed point)"]
  OTP[("OTP calibration store")] --> CAL
  CAL --> FRAME[("Frame and background stores")]
  FRAME --> PRES["Presence and background update"]
  FRAME --> LAB["Labeller and people count"]
  FRAME --> HOT["Overheat alarm"]
  PRES --> REGS["Register file and results"]
  LAB --> REGS
  HOT --> REGS
  REGS --> I2C["I2C target + INT"]
  I2C --> HOST["Host controller"]
  REF["Bias, reference, regulator, POR"] --> AFE
  OSC["Main and wake oscillators, wake timer"] --> CAL
  TEST["TEST and analog test-bus pads"] --> REGS
```

## 3. Production target

| ID | Category | Parameter | Min | Typ | Max | Unit | Conditions | Req | Basis | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SPEC-001 | Compute | Presence detection rate, WL-01 | 95 | — | — | % | One still seated person at 3 m, 20 to 26 °C ambient, recorded test set of REQ-PERF-015 [S1] | REQ-PERF-001 | WL-01 | Low |
| SPEC-002 | Compute | Presence latency, WL-02 | — | — | 1 | s | Person entering the field of view to flag or interrupt change, at 10 frames/s [S1] | REQ-PERF-002 | WL-02 | Medium |
| SPEC-003 | Compute | Exact people-count rate, WL-03 | 90 | — | — | % | 0 to 5 people, ceiling mount 2.5 to 3 m, recorded test set [S1] | REQ-PERF-003 | WL-03 | Low |
| SPEC-004 | Compute | On-chip frame rate, full pipeline, WL-04 | 10 | — | — | frames/s | Calibration, presence and count; 83.35 ms of the 100 ms frame period allocated [S2] | REQ-PERF-004 | [S1] | Medium |
| SPEC-005 | Compute | Fast frame-rate option, WL-04 | 20 | — | — | frames/s | Optional mode (Could); not budgeted [S2] | REQ-PERF-014 | [S1] | Low |
| SPEC-006 | Compute | Overheat alarm latency, WL-07 | — | — | 1 | s | Object crossing the threshold to alarm flag and hottest-pixel index [S1] | REQ-PERF-010 | WL-07 | Medium |
| SPEC-007 | Compute | Overheat false alarms, WL-08 | — | — | 1 | per 1000 h | Normal appliance operation, recorded set of appliance cycles [S1] | REQ-PERF-011 | WL-08 | Low |
| SPEC-008 | Compute | Absolute object-temperature accuracy, WL-16 | −2.5 | — | 2.5 | °C | Object 0 to 80 °C, against a reference blackbody; parity with COMP-panasonic-grid-eye-amg8833 [S1][S7] | REQ-PERF-008 | WL-16 | Low |
| SPEC-009 | Compute | Noise-equivalent temperature difference, WL-06 | — | — | 0.25 | K | 10 frames/s, uniform blackbody [S1] | REQ-PERF-009 | WL-06 | Low |
| SPEC-010 | Compute | Swipe direction accuracy, WL-09 | 90 | — | — | % | Hand at 0.1 to 0.3 m (Could) [S1] | REQ-PERF-013 | WL-09 | Low |
| SPEC-011 | Software | Recorded verification test set | 1000 | — | — | frames | Raw 8x8 frames covering empty rooms, 1 to 5 people and a hot object, labelled per frame [S1] | REQ-PERF-015 | [S1] | Medium |
| SPEC-012 | Numerics | Datapath number format | — | 16-bit fixed point; gain Q4.12, 32-bit accumulator | — | — | Calibration, presence and count, WL-01 to WL-05; formats of ADR-0004 [S1] | REQ-NUM-001 | [S1] | High |
| SPEC-013 | Numerics | Calibrated pixel output step | — | 0.25 | — | °C | 16-bit signed register value [S1][S4] | REQ-NUM-002 | [S1] | High |
| SPEC-014 | Numerics | ADC resolution | 16 | — | — | bit | Each pixel channel [S1] | REQ-NUM-004 | [S1] | Medium |
| SPEC-015 | Memory | Working storage (frame, background, history, configuration) | — | — | 4096 | bit | 2882 bits allocated [S2] | REQ-MEM-004 | [S2] | Medium |
| SPEC-016 | Memory | On-chip non-volatile calibration store (OTP) | 2560 | — | — | bit | 2048 pixel-coefficient bits plus 448 other allocated bits [S2] | REQ-MEM-005 | [S2] | Medium |
| SPEC-017 | Memory | State retained in sleep | 1100 | — | — | bit | 984 bits allocated: 768 background, 140 configuration, 76 status and result [S2][S3] | REQ-MEM-006 | [S3] | Medium |
| SPEC-018 | Interfaces | Host interface | — | I2C target, Fast mode | 400 | kHz | 7-bit address, 8-bit auto-incrementing pointer, no clock stretching [S4] | REQ-IF-001 | [S4] | High |
| SPEC-019 | Interfaces | Selectable I2C addresses | 2 | 0x69 (ADDR high), 0x68 (ADDR low) | — | addresses | ADDR pin; 0x69 matches the reference part's open driver [S4] | REQ-IF-009 | [S4] | High |
| SPEC-020 | Interfaces | Host readout time, 128 frame bytes plus 4 result bytes, WL-12 | — | — | 5 | ms | 400 kHz; 3.11 ms allocated [S2] | REQ-PERF-012 | [S2] | Medium |
| SPEC-021 | Interfaces | Register map | — | Results 0x7C to 0x7F, frame 0x80 to 0xFF | — | — | One 132-byte read from 0x7C returns results and frame [S4] | REQ-IF-003 | [S4] | High |
| SPEC-022 | Interfaces | Interrupt output | — | — | 1 | frame period | Asserts on presence, count or alarm event; open drain, polarity by register bit [S1][S4] | REQ-IF-002 | [S4] | Medium |
| SPEC-023 | Interfaces | Host-set thresholds and zones | — | 2 alarm thresholds, 1 presence threshold | 4 | zones | Next frame uses a written value [S1] | REQ-IF-004 | [S1] | Medium |
| SPEC-024 | Interfaces | Thermopile-die channels | — | 64 pixels + 1 die temperature | — | channels | Partner die through the on-chip front end; electrical interface open (OI-01) [S1][S4] | REQ-IF-008 | [S4] | Medium |
| SPEC-025 | Interfaces | Thermopile die types supported by the pixel and gain table | 2 | — | — | types | Could; no raw-output die source found yet (RISK-010) [S1] | REQ-IF-010 | [S1] | Low |
| SPEC-026 | Power | Average active power, WL-10 | — | — | 5 | mW | 10 frames/s, 3.3 V, typical, 25 °C, sensor die excluded; 3.85 mW allocated [S2][S3] | REQ-PWR-001 | [S3] | Low |
| SPEC-027 | Power | Idle power | — | — | 0.5 | mW | Front end and ADC off, oscillator on, results readable; entry at most 200 µs, exit at most 2000 µs [S3] | REQ-PWR-003 | [S3] | Low |
| SPEC-028 | Power | Sleep power with state kept, WL-11 | — | — | 20 | µW | 25 °C typical; 16 µW allocated; entry at most 1000 µs [S2][S3] | REQ-PWR-002 | [S3] | Low |
| SPEC-029 | Power | Duty-cycled average power | — | — | 0.6 | mW | 1 frame/s with sleep between frames, sensor die excluded; 542.9 µW at the state caps [S3] | REQ-PWR-005 | [S3] | Medium |
| SPEC-030 | Power | Wake to first I2C read from sleep | — | — | 5 | ms | Returns the retained results of the last frame; 1600 µs allocated [S3] | REQ-PWR-004 | [S3] | Medium |
| SPEC-031 | Power | Supply voltage | 2.97 | 3.3 | 3.63 | V | ±10%; all functional requirements hold [S1] | REQ-PWR-006 | [S1] | High |
| SPEC-032 | Power | Power states | — | Active, idle, sleep, off | — | — | Off exit at most 10000 µs [S3] | REQ-PWR-003 | [S3] | High |
| SPEC-033 | Thermal | Operating ambient range | −20 | — | 85 | °C | Accuracy and alarm requirements hold (SPEC-008, SPEC-006) [S1] | REQ-REL-001 | [S1] | Medium |
| SPEC-034 | Clock | Frame period from the on-chip oscillator | 95 | 100 | 105 | ms | No external crystal; ±5% [S1]; oscillator about 8 MHz [S3] | REQ-CLK-002 | [S1] | Medium |
| SPEC-035 | Clock | Wake timer range | 0.1 | — | 60 | s | Programmable by the host [S1] | REQ-CLK-003 | [S1] | Medium |
| SPEC-036 | Process | Production node | — | 180 nm-class mixed-signal with OTP, on-chip front end and 16-bit ADC | — | — | ADR-0003; GF180MCU is the area reference node [S2] | REQ-PROC-005 | [S2] | Medium |
| SPEC-037 | Area | Production die area | — | 5.0 | 16 | mm² | Cap 4 × 4 mm (user decision, ADR-0003); Typ is the budget estimate [S1][S2] | REQ-AREA-003 | [S2] | Medium |
| SPEC-038 | Package | Module outline | — | — | 11.6 × 8.0 × 4.3 | mm | Footprint of the 8x8 reference part, two-die module [S1] | REQ-PKG-001 | [S1] | Medium |
| SPEC-039 | Package | Field-of-view variants | 2 | — | — | variants | One at or below 36°, one at or above 60° [S1] | REQ-PKG-002 | [S1] | Low |
| SPEC-040 | Package | Module unit cost | — | — | 7 | USD | Year-3 volume [S1] | REQ-PKG-003 | [S1] | Low |
| SPEC-041 | Security | Result-only mode | — | Frame registers read 0 | — | — | Presence, count and alarm stay readable [S1] | REQ-SEC-001 | [S1] | High |
| SPEC-042 | Security | Result-only mode kept through sleep | 100 | — | — | cycles | Sleep and wake cycles with the mode bit still set [S1] | REQ-SEC-002 | [S1] | Medium |
| SPEC-043 | Reliability | Reliability qualification | — | JEDEC HTOL, ESD, MSL, zero failures | — | — | Production plan [S1] | REQ-REL-002 | [S1] | Medium |
| SPEC-044 | Debug | Raw-frame injection over I2C | 1000 | — | — | frames | Injected frames written to 0x80 to 0xFF reproduce the golden outputs [S1][S4] | REQ-DBG-001 | [S1] | High |
| SPEC-045 | Debug | Status register | — | 16-bit frame counter, 8 error flags | — | — | Counter increments by 1 per processed frame [S1][S4] | REQ-DBG-002 | [S4] | High |
| SPEC-046 | Debug | Production test access | — | 1 TEST pad, 1 analog test-bus pad | — | — | Scan-in, scan-out and scan clock on ADDR, INT and SCL while TEST is high [S1][S4] | REQ-DBG-003 | [S4] | High |
| SPEC-047 | Software | Host driver and example program | — | Builds in a clean checkout; reads frame, count and alarm | — | — | Reference host [S1] | REQ-SW-001 | [S1] | Medium |
| SPEC-048 | Software | Golden model release | — | Python model of calibration, presence and count | — | — | Reproduces the RTL output on the 1000 frames of WL-14 [S1] | REQ-SW-002 | WL-14 | Medium |
| SPEC-049 | Software | Test set release | — | — | 1 | percentage point | Third-party rates against published rates; open licence [S1] | REQ-SW-003 | [S1] | Medium |
| SPEC-050 | Software | RTL and golden model licence | — | Apache-2.0 | — | — | Every released file carries the header [S1] | REQ-PROC-004 | [S1] | High |

## 4. Pilot tile target

| ID | Category | Parameter | Min | Typ | Max | Unit | Conditions | Req | Basis | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SPEC-501 | Process | PDK and shuttle | — | SkyWater Sky130, Tiny Tapeout TTSKY27a | — | — | GDS ready by 2027-04-30; backup TTSKY27b (ADR-0001) [S1] | REQ-PROC-001 | [S1] | High |
| SPEC-502 | Area | Tile footprint | — | 8x2 block, 16 tiles, 1 slot | 16 | tiles | Outline 1378.16 × 225.76 µm (user decision, ADR-0001) [S2] | REQ-AREA-002 | [S2] | High |
| SPEC-503 | Area | Standard-cell area | — | 0.0647 | 0.1867 | mm² | Max is the 8x2 usable area at 60% utilisation; Typ is the budget estimate, 34.65% fill [S2] | REQ-AREA-001 | [S2] | Medium |
| SPEC-504 | Process | Open-flow sign-off checks | — | — | 0 | violations | DRC and LVS in the open flow [S1] | REQ-PROC-002 | [S1] | High |
| SPEC-505 | Clock | Pilot clock | — | 10 | — | MHz | From the Tiny Tapeout demo board [S1] | REQ-CLK-001 | WL-15 | High |
| SPEC-506 | Compute | Cycles per frame, WL-15 | — | 75000 | 100000 | cycles | 10 MHz, SPI at its 1 MHz minimum; Typ is the allocated sum [S2] | REQ-PERF-005 | [S2] | Medium |
| SPEC-507 | Compute | Frames processed on-chip, WL-15 | 10 | — | — | frames/s | 10 MHz clock, raw frames over SPI from the carrier ADC [S1] | REQ-PERF-004, REQ-CLK-001 | WL-15 | Medium |
| SPEC-508 | Compute | Bit-exact agreement with the golden model, WL-14 | 100 | — | — | % of frames | 1000 recorded raw frames [S1] | REQ-PERF-006 | WL-14 | Medium |
| SPEC-509 | Compute | Absolute frame accuracy, WL-05 | −3 | — | 3 | °C | MVP-scaled; object 0 to 100 °C, carrier-board sensor and ADC, against a reference blackbody [S1] | REQ-PERF-007 | WL-05 | Low |
| SPEC-510 | Compute | Presence detection rate, WL-01 | 95 | — | — | % | Recorded test set, frames injected or from the carrier [S1] | REQ-PERF-001 | WL-01 | Low |
| SPEC-511 | Compute | Presence latency, WL-02 | — | — | 1 | s | 10 frames/s [S1] | REQ-PERF-002 | WL-02 | Medium |
| SPEC-512 | Compute | Exact people-count rate, WL-03 | 90 | — | — | % | 0 to 5 people, recorded test set [S1] | REQ-PERF-003 | WL-03 | Low |
| SPEC-513 | Compute | Overheat alarm latency, WL-07 | — | — | 1 | s | Rate-of-rise on a 16-entry frame-maximum history (ADR-0005) [S2] | REQ-PERF-010 | WL-07 | Medium |
| SPEC-514 | Numerics | Datapath and stored pixel formats | — | 16-bit fixed point; 12-bit Q10.2 stored pixels | — | — | Formats of ADR-0004 [S1] | REQ-NUM-001, REQ-NUM-003 | [S1] | High |
| SPEC-515 | Numerics | Calibrated pixel output step | — | 0.25 | — | °C | 16-bit signed register value [S1] | REQ-NUM-002 | [S1] | High |
| SPEC-516 | Memory | Pixel-state storage, registers only | — | 1794 | 2048 | bit | Frame, background, alarm history, working registers; no SRAM macro; Typ allocated [S2] | REQ-MEM-001 | [S2] | Medium |
| SPEC-517 | Memory | Frame and background store | — | 1536 | — | bit | 64 × 12 bits × 2 [S1] | REQ-MEM-002 | WL-13 | High |
| SPEC-518 | Memory | Configuration and status registers | — | 216 | 320 | bit | Typ allocated [S2] | REQ-MEM-007 | [S2] | Medium |
| SPEC-519 | Memory | Calibration coefficients streamed per frame | — | 128 × 16-bit | — | coefficients | From external SPI flash [S1] | REQ-MEM-003 | [S1] | High |
| SPEC-520 | Interfaces | Host interface | — | I2C target, Fast mode, address 0x69 or 0x68 | 400 | kHz | SCL on ui_in[0], SDA on uio[0] with board pull-up [S4] | REQ-IF-001 | [S4] | High |
| SPEC-521 | Interfaces | Host readout time, WL-12 | — | — | 5 | ms | 132 bytes at 400 kHz; 3.11 ms allocated [S2] | REQ-PERF-012 | [S2] | Medium |
| SPEC-522 | Interfaces | External ADC link | 1 | SPI mode 0 | — | MHz | MVP-scaled; 64 pixels per frame, 24 SPI clocks per pixel, 15.36 kbit/s at 10 frames/s [S2][S4] | REQ-IF-005 | [S4] | Medium |
| SPEC-523 | Interfaces | External flash link | 1 | SPI READ 0x03, 24-bit address, second chip select | — | MHz | 2048 data bits per frame, 20.8 kbit/s at 10 frames/s [S2][S4] | REQ-IF-006 | [S4] | High |
| SPEC-524 | Interfaces | Pins used | — | 4 inputs, 8 outputs, 1 bidirectional | 24 | pins | Cap 8 inputs, 8 outputs, 8 bidirectional plus clk and rst_n [S1][S4] | REQ-IF-007 | [S4] | High |
| SPEC-525 | Interfaces | Interrupt output | — | — | 1 | frame period | INT on uo_out[4]; polarity by register bit [S1][S4] | REQ-IF-002 | [S4] | Medium |
| SPEC-526 | Interfaces | Register map | — | Results 0x7C to 0x7F, frame 0x80 to 0xFF | — | — | Same map as production [S4] | REQ-IF-003 | [S4] | High |
| SPEC-527 | Interfaces | Host-set thresholds and zones | — | 2 alarm thresholds, 1 presence threshold | 4 | zones | Next frame uses a written value [S1] | REQ-IF-004 | [S1] | Medium |
| SPEC-528 | Power | Core power, active, WL-15 | — | 0.75 | 1 | mW | 1.8 V, 10 MHz, typical, 25 °C; Typ allocated; analysis only (shared chip supply) [S2][S3] | REQ-PWR-007 | [S3] | Low |
| SPEC-529 | Power | Core power, idle between frames | — | — | 0.3 | mW | Pipeline and store clocks gated; entry and exit at most 1 cycle [S3] | REQ-PWR-007 | [S3] | Low |
| SPEC-530 | Debug | Raw-frame injection over I2C | 1000 | — | — | frames | Injected frames reproduce the golden outputs [S1] | REQ-DBG-001 | [S1] | High |
| SPEC-531 | Debug | Status register and status pins | — | 16-bit frame counter, 8 error flags; heartbeat, presence, alarm pins | — | — | Counter increments by 1 per processed frame [S1][S4] | REQ-DBG-002 | [S4] | High |
| SPEC-532 | Security | Result-only mode | — | Frame registers read 0 | — | — | Presence, count and alarm stay readable [S1] | REQ-SEC-001 | [S1] | High |
| SPEC-533 | Package | Pilot test setup | — | Chip on the Tiny Tapeout dev kit plus carrier board with thermopile array, ADC and SPI flash | — | — | Live frames delivered at 10 frames/s [S1] | REQ-PROC-003 | [S1] | Medium |
| SPEC-534 | Software | Golden model, test set and recorded frames | 1000 | — | — | frames | Released Python model reproduces RTL output; test set under an open licence [S1] | REQ-SW-002, REQ-SW-003, REQ-PERF-015 | WL-14 | Medium |

Decisions behind these rows: ADR-0001 (pilot shuttle, die split and 8x2 block), ADR-0002 (I2C, register map, pins, SPI, test access), ADR-0003 (production node and 16 mm² cap), ADR-0004 (number formats), ADR-0005 (pilot overheat history).

## 5. Categories not covered

| Table | Category | Status | Reason |
| --- | --- | --- | --- |
| Production | Safety | n/a | Automotive profile off; no ASIL or AEC-Q100 target |
| Pilot | Thermal | n/a | Engineering samples on a lab bench; the pilot is not judged on temperature range |
| Pilot | Reliability | n/a | Engineering samples carry no qualification (LIR-PR-NRE-COST-MODEL) |
| Pilot | Safety | n/a | Automotive profile off |

Every other category has at least one row in each table.

## 6. MVP scale

The MRD scales the first product down from Panasonic Grid-EYE as the market reference [S8]. Rows marked `MVP-scaled`:

| SPEC row | REQ | MVP target | Market reference value | Scale |
| --- | --- | --- | --- | --- |
| SPEC-509 | REQ-PERF-007 | Pilot accuracy within ±3 °C over 0 to 100 °C [S1] | Within ±2.5 °C over 0 to 80 °C (BM-02) [S7] | Relaxed on the pilot; production keeps parity in SPEC-008 |
| SPEC-522 | REQ-IF-005 | External ADC over SPI on the carrier board [S1] | Integrated ADC with digital readout [S8] | Removed from the pilot die; production integrates it (SPEC-014, SPEC-024) |

## 7. Comparison with top competitors

The top three competitors by adjusted weighted total in the scorecard are COMP-melexis-mlx90642 (4.13), COMP-panasonic-grid-eye-amg8833 (3.98) and COMP-heimann-sensor-htpa8x8d (3.94); OURS scores 4.86 at Low confidence [S6]. OURS values are production targets from section 3, not measurements.

**No competitor value has High confidence:** the vendor datasheets could not be read (HTTP 403 or binary PDFs), so competitor values come from vendor pages, press releases, distributors and derived figures [S6][S7]. Competitor NETD figures are restated to 10 frames/s (normalized); power figures include the competitor's sensor die, unlike SPEC-026; prices are distributor prices at the stated quantity, not module costs.

| Criterion (scorecard weight) | OURS (target) | COMP-melexis-mlx90642 | COMP-panasonic-grid-eye-amg8833 | COMP-heimann-sensor-htpa8x8d | Basis |
| --- | --- | --- | --- | --- | --- |
| On-sensor answers (0.25) | Presence, count, alarm (SPEC-001, SPEC-003, SPEC-006) | Temperature frame only | Temperature frame only | Temperature frame only | [S6], Medium for competitors |
| Temperature accuracy (0.12) | ±2.5 °C, 0 to 80 °C (SPEC-008) | n/a (not read) | ±2.5 °C, 0 to 80 °C (BM-02, Low) | n/a (not published) | [S7] |
| Noise at 10 frames/s (0.12) | ≤ 0.25 K (SPEC-009) | 0.145 K restated, 32x24 array (BM-10, Low) | n/a (not published) | 0.316 K restated (BM-05, Low) | [S7], normalized |
| Frame rate and readout (0.10) | ≥ 10 frames/s, I2C 400 kHz (SPEC-004, SPEC-018) | 2 to 16 Hz, I2C | 10 frames/s, I2C (BM-01, Medium) | Up to 89 Hz, I2C | [S6][S7] |
| Power (0.12) | ≤ 5 mW, sensor die excluded (SPEC-026) | n/a (not published) | 15 mW incl. sensor die (BM-03, Low) | 13 mW incl. sensor die (BM-06, Low) | [S7], not normalized |
| Privacy (0.06) | Result-only mode (SPEC-041) | None documented | None documented | None documented | [S6] |
| Cost and availability (0.10) | ≤ USD 7 module cost (SPEC-040) | n/a (no public price) | USD 18.43 at 1000 (BM-04, Low) | n/a (no public price) | [S7], price versus cost |

Full scoring: `docs/product-research/competition/scorecard.md`.

## 8. Open items

| ID | Question | Owner | Due gate | Risk |
| --- | --- | --- | --- | --- |
| OI-01 | Analog electrical interface to the partner thermopile die (bond-pad pitch, signal levels, reference scheme); planning value 66 bond pads at 75 µm pitch [S2] | chief-architect | G3 | RISK-010 |
| OI-02 | Production front-end, ADC, OTP and oscillator areas and powers rest on judgement with no open anchor (SPEC-026 to SPEC-028, SPEC-037) | chief-architect | G3 | RISK-018 |
| OI-03 | Confirm the reference part's alternate address 0x68 and pixel format against its datasheet (SPEC-019, SPEC-021) [S4] | chief-architect | S5, before G3 | RISK-017 |
| OI-04 | Digital tile price and booking for 16 tiles on TTSKY27a (SPEC-502) | program-manager | G3 | RISK-011 |
| OI-05 | Sleep power at the 85 °C top of the ambient range against the 20 µW cap (SPEC-028, SPEC-033) | chief-architect | G3 | RISK-019 |
| OI-06 | Result-only privacy lead not to be claimed externally until a second datasheet search finds no counter-example (SPEC-041) [S8] | product-manager | Before any external marketing claim, at the latest G3 | RISK-016 |

## Sources

- [S1] `docs/product-research/requirements/srs.md` (LIR-PR-SRS), read 2026-12-15: REQ-PERF-001 to REQ-PERF-015, REQ-PWR-001 to REQ-PWR-007, REQ-AREA-001 to REQ-AREA-003, REQ-MEM-001 to REQ-MEM-007, REQ-NUM-001 to REQ-NUM-004, REQ-IF-001 to REQ-IF-010, REQ-SW-001 to REQ-SW-003, REQ-SEC-001, REQ-SEC-002, REQ-PKG-001 to REQ-PKG-003, REQ-REL-001, REQ-REL-002, REQ-DBG-001 to REQ-DBG-003, REQ-CLK-001 to REQ-CLK-003, REQ-PROC-001 to REQ-PROC-005, with their acceptance values.
- [S2] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET), read 2026-12-15: roots and allocations of the area, power, storage, frame-cycle, frame-time, readout and SPI-traffic trees; 8x2 outline and tile-fit run; production die estimate; pad planning values.
- [S3] `docs/product-research/requirements/power-states.md` (LIR-PR-POWER-STATES), read 2026-12-15: state powers, entry and exit latencies, retained bits, duty-cycle sum, operating points.
- [S4] `docs/product-research/requirements/interfaces.md` (LIR-PR-INTERFACES), read 2026-12-15: I2C target, addresses 0x69 and 0x68, register map, SPI mode 0, flash READ 0x03, production test access, pilot pin map.
- [S5] `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), read 2026-12-15: WL-01 to WL-16 conditions.
- [S6] `docs/product-research/competition/scorecard.md` (LIR-PR-SCORECARD), read 2026-12-15: scores, score basis, evidence confidence (no competitor above Medium), weighted totals.
- [S7] `docs/product-research/competition/benchmarks.md` (LIR-PR-BENCHMARKS), read 2026-12-15: BM-01 to BM-10 with confidence.
- [S8] `docs/product-research/concept/mrd.md` (LIR-PR-MRD), read 2026-12-15: differentiators and MVP scope against Grid-EYE.

## Assumptions

- [A1] Confidence rule used in this sheet: High for decided interface, format and process choices (ADRs, standards); Medium for values from the budget arithmetic or from a requirement with a defined measurement; Low for accuracy, detection, noise, power and cost targets that depend on undesigned analog parts, unrecorded test sets or unquoted costs.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | chief-architect | First target sheet from LIR-PR-SRS, LIR-PR-PPA-BUDGET, LIR-PR-POWER-STATES and LIR-PR-INTERFACES: 50 production and 34 pilot rows, comparison with the top three competitors |
| 0.2 | 2026-12-15 | chief-architect | G2 review text fixes: OI-02 linked to RISK-018, OI-05 to RISK-019, OI-03 due at S5 before G3, OI-06 due before any external claim (latest G3); ADR-0005 cited; no number changes |
| 1.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
