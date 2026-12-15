# PPA budget: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-PPA-BUDGET | 1.0 | Approved | 2026-12-15 | chief-architect |

**Product:** LIR, an eight-by-eight thermopile-array sensor SoC (kind SoC, not an NPU)
**Inputs:** `docs/product-research/requirements/srs.md` (LIR-PR-SRS), `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL), `docs/product-research/concept/tile-fit.toml`, `docs/product-research/competition/benchmarks.md` (LIR-PR-BENCHMARKS)
**Decisions behind this budget:** ADR-0001 (pilot form, PDK, shuttle and tile shape), ADR-0002 (host interface and pilot pins), ADR-0003 (production node class and die-area cap), ADR-0004 (fixed-point number formats).

## 1. How to read this budget

- Each `Metric` value is one budget tree, written `<Quantity> (<scope>)`, scope `pilot` (the Tiny Tapeout Sky130 digital die) or `production` (the commercial mixed-signal die of the deferred track). The two trees are kept apart and use the same block names where the block is the same.
- Budgets are additive caps (power, time-weighted average power, area, cycles, serial latency, storage bits, link traffic). At every parent: children sum ≤ parent budget − parent margin. Margins are reserve held at that level, not handed to children.
- Kind SoC: following the skill's "Other SoCs" rule, the blocks are the sensor pipeline (calibration, presence, labeller, overheat), the host and sensor links, control, register storage and, in production, the analog front end, ADC, references, oscillators, one-time-programmable (OTP) calibration store and IO ring. There is no SRAM or DRAM: on-chip memory is register storage, budgeted in bits, so the `SRAM capacity` and `DRAM bandwidth` trees of the template are replaced by the storage trees below and by the pilot SPI traffic tree.
- Trees read by the next S3 documents:

| Tree | Read by | For |
| --- | --- | --- |
| `Power (pilot)`, `Power (production)` | power-state-spec, target-spec-sheet | Active power |
| `Idle power (pilot)`, `Idle power (production)` | power-state-spec | Idle state |
| `Retention power (production)` | power-state-spec | Sleep (retention) state, REQ-PWR-002 |
| `Duty-cycle average power (production)` | power-state-spec, target-spec-sheet | REQ-PWR-005 average |
| `Sleep entry latency`, `Sleep exit latency`, `Idle entry latency`, `Idle exit latency`, `Off entry latency`, `Off exit latency` (production) | power-state-spec | Entry and exit latency columns |
| `Retained state (production)` | power-state-spec | Retained memory in sleep, REQ-MEM-006 |
| `Pixel-state storage (pilot)`, `Configuration and status registers (pilot)`, `Working storage (production)`, `Calibration store (production)` | interface-spec, target-spec-sheet | Register map size, on-chip memory rows |
| `Host readout time (pilot)`, `Host readout time (production)`, `SPI traffic (pilot)`, `Frame cycles (pilot)`, `Frame time (production)` | interface-spec, target-spec-sheet | I2C and SPI link rates, frame timing |

## 2. Pilot tile budgets

**Tile fit (estimate mode, block chosen by the user).** The state's `tile` is `estimate`. The pilot leaves below sum to 64692.1 µm² of standard cells [A1][A3][S4][S5][S6]. At the planned 60% placement utilisation [A2] that needs a block outline of at least 107820 µm² [A2]. `tile_fit.py` reports 3x2 as the smallest shape that fits, at 93.87% fill [S17]. The chief architect proposed 4x2 (70.0% fill) for estimate reserve. **The user chose an 8x2 block (16 tiles, 1 slot) on 2026-12-15**, the largest Sky130 shape [S8], to leave room for on-chip features added later (ADR-0001, Accepted) [A21].

- Outline: 1378.16 × 225.76 µm = 311133.4 µm² [S3].
- Usable at 60%: 186680.0 µm² [A2][S17].
- Fill: 64692.1 ÷ 186680.0 = 34.65%, headroom 121987.9 µm² [S17].

The cost is about EUR 560 more than 4x2 (8 more tiles at EUR 70, unverified for digital tiles) [S14]. The root below is the 8x2 outline, so `budget_valid` checks the fit from now on. The Tiny Tapeout rule of thumb of about 320 flip-flops per tile [S7] puts the 2114 storage bits of this budget at about 6.6 tiles [A4][A5], well inside 16. One tile is about 167 × 108 µm [S8]; multi-tile blocks are taken at their outline, which includes the channels between tiles [S3].

`tile_fit.py` output, fixed mode `tiles = "8x2"`, 1 slot, run 2026-12-15 on a copy of `tile-fit.toml` with `cell_area_mm2 = 0.064692` [S17]:

| Configuration | Tiles | Area | Usable at utilisation | Fits |
| --- | --- | --- | --- | --- |
| 3x2 | 6 [S17] | 0.1149 mm² [S17] | 0.0689 mm² [S17] | Yes, 93.87% fill [S17] |
| 4x2 | 8 [S17] | 0.1541 mm² [S17] | 0.0925 mm² [S17] | Yes, 70.0% fill [S17] |
| 6x2 | 12 [S17] | 0.2326 mm² [S17] | 0.1396 mm² [S17] | Yes |
| 8x2, booked | 16 [S17] | 0.3111 mm² [S17] | 0.1867 mm² [S17] | Yes, headroom 0.1220 mm² [S17] |

The bigger block does not change the pilot power caps. The added area holds fill and decap cells, whose leakage is inside the 0.05 mW leakage leaf of the power trees [A6]. If later features fill the block, the power trees are re-budgeted with them.

### Area (pilot)

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Pilot die, 8x2 block | Area (pilot) | 311133.4 [S3] [A21] | µm² | 40% [A2] | — | REQ-AREA-001, REQ-AREA-002 |
| Calibration datapath | Area (pilot) | 5630.4 [A1] [S4] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-PERF-004, REQ-NUM-001 |
| Presence and background update | Area (pilot) | 1876.8 [A1] [S4] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-PERF-001 |
| Labeller and people count | Area (pilot) | 3002.9 [A1] [S4] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-PERF-003 |
| Overheat alarm | Area (pilot) | 1126.1 [A1] [S4] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-PERF-010 |
| I2C target | Area (pilot) | 3002.9 [A1] [S4] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-IF-001 |
| SPI master, ADC and flash | Area (pilot) | 1126.1 [A1] [S4] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-IF-005, REQ-IF-006 |
| Control, frame timer and status | Area (pilot) | 3002.9 [A1] [S4] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-DBG-002 |
| Frame store, 768 bits | Area (pilot) | 15374.7 [A3] [S5] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-MEM-002 |
| Background store, 768 bits | Area (pilot) | 15374.7 [A3] [S5] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-MEM-002 |
| Alarm history, 192 bits | Area (pilot) | 3843.7 [A3] [A4] [S5] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-PERF-010 |
| Pipeline working registers, 66 bits | Area (pilot) | 1321.3 [A3] [A4] [S5] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-PERF-003 |
| Configuration and status registers, 320 bits | Area (pilot) | 10009.6 [A3] [A5] [S5] [S6] | µm² | 0 | Pilot die, 8x2 block | REQ-AREA-001, REQ-IF-004 |

Arithmetic: logic leaves are gate equivalents (GE) × 3.7536 µm² per NAND2 [S4]. That gives 1500 GE = 5630.4, 500 GE = 1876.8, 800 GE = 3002.9 (three blocks) and 300 GE = 1126.1 (two blocks). The logic total is 5000 GE = 18768.1 µm² [A1]. Storage leaves are bits × 20.0192 µm² per `dfxtp_1` flip-flop [S5]: 768 bits = 15374.7, 192 bits = 3843.7 and 66 bits = 1321.3. Configuration bits each add a `mux2_1` write-enable mux of 11.2608 µm² [S6], so 320 × 31.28 = 10009.6 µm² [A3]. Leaves: 18768.1 + 15374.7 + 15374.7 + 3843.7 + 1321.3 + 10009.6 = 64692.1 µm². Root less margin: 311133.4 × (1 − 0.40) = 186680.0 µm² ≥ 64692.1. Headroom: 121987.9 µm².

### Power (pilot)

Average core power over a WL-15 run at 1.8 V, 10 MHz, typical corner, 25 °C [A6].

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Pilot core | Power (pilot) | 1 [A6] | mW | 20% [A6] | — | REQ-PWR-007 |
| Clock tree and register clocking | Power (pilot) | 0.25 [A6] | mW | 0 | Pilot core | REQ-PWR-007 |
| Calibration datapath | Power (pilot) | 0.15 [A6] | mW | 0 | Pilot core | REQ-PWR-007 |
| Presence, labeller and overheat | Power (pilot) | 0.1 [A6] | mW | 0 | Pilot core | REQ-PWR-007 |
| I2C target | Power (pilot) | 0.05 [A6] | mW | 0 | Pilot core | REQ-PWR-007, REQ-IF-001 |
| SPI master, ADC and flash | Power (pilot) | 0.1 [A6] | mW | 0 | Pilot core | REQ-PWR-007, REQ-IF-005 |
| Control, frame timer and status | Power (pilot) | 0.05 [A6] | mW | 0 | Pilot core | REQ-PWR-007 |
| Leakage | Power (pilot) | 0.05 [A6] | mW | 0 | Pilot core | REQ-PWR-007 |

Arithmetic [A6]: 0.25 + 0.15 + 0.1 + 0.05 + 0.1 + 0.05 + 0.05 = 0.75 mW ≤ 1 − 20% = 0.8 mW.

### Idle power (pilot)

Between frames: pipeline and store clocks gated; clock root, frame timer and I2C target running [A7].

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Pilot core | Idle power (pilot) | 0.3 [A7] | mW | 10% [A7] | — | REQ-PWR-007 |
| Clock tree and register clocking | Idle power (pilot) | 0.12 [A7] | mW | 0 | Pilot core | REQ-PWR-007 |
| Control, frame timer and status | Idle power (pilot) | 0.05 [A7] | mW | 0 | Pilot core | REQ-PWR-007 |
| I2C target | Idle power (pilot) | 0.05 [A7] | mW | 0 | Pilot core | REQ-PWR-007, REQ-IF-001 |
| Leakage | Idle power (pilot) | 0.05 [A7] | mW | 0 | Pilot core | REQ-PWR-007 |

Arithmetic [A7]: 0.12 + 0.05 + 0.05 + 0.05 = 0.27 mW ≤ 0.3 − 10% = 0.27 mW. The pilot has no sleep, retention or off state of its own, and clock gating takes one cycle, so it has no transition-latency trees. Power-state rows for the pilot are only active and idle.

### Pixel-state storage (pilot)

Answer to the requirements engineer's question (a) (SRS section 5, RISK-007), recorded as ADR-0005. On the pilot, the frame-maximum history replaces the "1 history frame" of WL-07; the WL-07 target (alarm within 1 s) is unchanged. The per-pixel rate-of-rise history frame (768 bits [S1]) is **not** carried on the pilot. The pilot overheat path keeps a 16-entry history of the frame maximum instead (192 bits) [A4]. Reusing the background store was rejected: the background adapts slowly to the empty room, so a rate measured against it is a deviation from baseline that a person entering the view also triggers, and it would couple the presence and alarm paths. Growing the tiles just for the history was rejected because the 768-bit frame alone costs 15374.7 µm² [S5], about one and a half usable tiles [A2]. The pixel state is then 1794 bits, inside the unchanged 2048-bit cap of REQ-MEM-001. Configuration and status registers move to their own cap (next tree; SRS change request in section 6).

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Pixel state | Pixel-state storage (pilot) | 2048 [S1] | bit | 10% [A18] | — | REQ-MEM-001 |
| Frame store | Pixel-state storage (pilot) | 768 [S1] | bit | 0 | Pixel state | REQ-MEM-002, REQ-NUM-003 |
| Background store | Pixel-state storage (pilot) | 768 [S1] | bit | 0 | Pixel state | REQ-MEM-002, REQ-NUM-003 |
| Alarm history | Pixel-state storage (pilot) | 192 [A4] | bit | 0 | Pixel state | REQ-PERF-010, REQ-PERF-011 |
| Pipeline working registers | Pixel-state storage (pilot) | 66 [A4] | bit | 0 | Pixel state | REQ-PERF-003, REQ-PERF-010 |

Arithmetic [S1][A4][A18]: 768 + 768 + 192 + 66 = 1794 bits ≤ 2048 − 204.8 = 1843.2 bits.

### Configuration and status registers (pilot)

Cap from REQ-MEM-007 (320 bits) [S1], with 216 bits allocated [A5].

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Register file | Configuration and status registers (pilot) | 320 [S1] | bit | 10% [A18] | — | REQ-MEM-007 |
| Thresholds | Configuration and status registers (pilot) | 48 [A5] | bit | 0 | Register file | REQ-IF-004 |
| Count zones | Configuration and status registers (pilot) | 48 [A5] | bit | 0 | Register file | REQ-IF-004 |
| Mode and control bits | Configuration and status registers (pilot) | 20 [A5] | bit | 0 | Register file | REQ-IF-002, REQ-SEC-001, REQ-DBG-001 |
| Flash base address | Configuration and status registers (pilot) | 24 [A5] | bit | 0 | Register file | REQ-IF-006 |
| Result registers | Configuration and status registers (pilot) | 32 [S1] | bit | 0 | Register file | REQ-IF-003 |
| Zone counts | Configuration and status registers (pilot) | 12 [A5] | bit | 0 | Register file | REQ-IF-004 |
| Frame counter and error flags | Configuration and status registers (pilot) | 24 [A5] | bit | 0 | Register file | REQ-DBG-002 |
| I2C register pointer | Configuration and status registers (pilot) | 8 [A5] | bit | 0 | Register file | REQ-IF-003 |

Arithmetic [A5][A18]: 48 + 48 + 20 + 24 + 32 + 12 + 24 + 8 = 216 bits ≤ 320 − 32 = 288 bits.

### Frame cycles (pilot)

Serial stages of one frame at the 10 MHz pilot clock, with no overlap assumed [A8]. Confirms the requirements engineer's A1 (100000 cycles per frame).

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| One frame, WL-15 | Frame cycles (pilot) | 100000 [S1] | cycles | 20% [A8] | — | REQ-PERF-005 |
| Read 64 pixels from the ADC over SPI | Frame cycles (pilot) | 16000 [A8] | cycles | 0 | One frame, WL-15 | REQ-PERF-005, REQ-IF-005 |
| Read 128 coefficients from flash over SPI | Frame cycles (pilot) | 22000 [A8] | cycles | 0 | One frame, WL-15 | REQ-PERF-005, REQ-IF-006, REQ-MEM-003 |
| Calibration | Frame cycles (pilot) | 15000 [A8] | cycles | 0 | One frame, WL-15 | REQ-PERF-005 |
| Presence and background update | Frame cycles (pilot) | 5000 [A8] | cycles | 0 | One frame, WL-15 | REQ-PERF-005, REQ-PERF-002 |
| Labeller and people count | Frame cycles (pilot) | 10000 [A8] | cycles | 0 | One frame, WL-15 | REQ-PERF-005, REQ-PERF-003 |
| Overheat alarm | Frame cycles (pilot) | 5000 [A8] | cycles | 0 | One frame, WL-15 | REQ-PERF-005, REQ-PERF-010 |
| Results update and interrupt | Frame cycles (pilot) | 2000 [A8] | cycles | 0 | One frame, WL-15 | REQ-PERF-005, REQ-IF-002 |

Arithmetic: 16000 + 22000 + 15000 + 5000 + 10000 + 5000 + 2000 = 75000 cycles ≤ 100000 − 20% = 80000 cycles. At the 1 MHz minimum SPI clock, each SPI clock is 10 system cycles [A8]. The ADC read is 64 × 24 SPI clocks = 1536 SPI clocks = 15360 cycles, and the flash read is 2048 + 32 = 2080 SPI clocks = 20800 cycles [A8]. Calibration needs 64 × (3 × 18 + 10) = 4096 cycles with an iterative multiplier [A8]. 75000 cycles is 7.5% of the 1000000 cycles available per frame at 10 frames/s [S2].

### SPI traffic (pilot)

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| SPI link at its 1 MHz minimum | SPI traffic (pilot) | 1000 [S1] | kbit/s | 50% [A20] | — | REQ-IF-005, REQ-IF-006 |
| ADC pixel reads | SPI traffic (pilot) | 15.36 [A20] | kbit/s | 0 | SPI link at its 1 MHz minimum | REQ-IF-005 |
| Flash coefficient reads | SPI traffic (pilot) | 20.8 [A20] | kbit/s | 0 | SPI link at its 1 MHz minimum | REQ-IF-006, REQ-MEM-003 |

Arithmetic [A20]: 1536 × 10 = 15360 bit/s and 2080 × 10 = 20800 bit/s at 10 frames/s; 15.36 + 20.8 = 36.16 kbit/s ≤ 1000 − 50% = 500 kbit/s.

### Host readout time (pilot)

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Read 132 bytes at 400 kHz | Host readout time (pilot) | 5000 [S1] | µs | 10% [A9] | — | REQ-PERF-012 |
| Address and pointer phase | Host readout time (pilot) | 100 [A9] [S16] | µs | 0 | Read 132 bytes at 400 kHz | REQ-PERF-012, REQ-IF-001 |
| Data, 132 bytes | Host readout time (pilot) | 3000 [A9] [S16] | µs | 0 | Read 132 bytes at 400 kHz | REQ-PERF-012, REQ-IF-003 |
| Stop and bus free | Host readout time (pilot) | 10 [A9] [S16] | µs | 0 | Read 132 bytes at 400 kHz | REQ-PERF-012 |

Arithmetic: 3 address and pointer bytes plus start and repeated start take 29 bit-times × 2.5 µs = 72.5 µs; 132 × 9 = 1188 bit-times × 2.5 µs = 2970 µs [S16][A9]; leaves 100 + 3000 + 10 = 3110 µs ≤ 5000 − 10% = 4500 µs. The pilot never stretches the clock [A9].

## 3. Production budgets

Production numbers are estimates for a 180 nm-class mixed-signal node with an on-chip front end, ADC and OTP (ADR-0003). Area uses the GF180MCU anchors as the reference 180 nm node [S10][S11] (Low confidence). Power uses block estimates at 3.3 V supply, typical corner, 25 °C (Low confidence).

### Power (production)

Average SoC power at 10 frames/s from 3.3 V, sensor die excluded, WL-10 [S1].

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Device | Power (production) | 5 [S1] | mW | 20% [A10] | — | REQ-PWR-001 |
| Analog front end | Power (production) | 1.5 [A10] | mW | 0 | Device | REQ-PWR-001, REQ-PERF-009 |
| ADC, 16-bit | Power (production) | 1 [A10] | mW | 0 | Device | REQ-PWR-001, REQ-NUM-004 |
| Bias, reference, regulator and reset | Power (production) | 0.5 [A10] | mW | 0 | Device | REQ-PWR-001, REQ-PWR-006 |
| Oscillators and wake timer | Power (production) | 0.1 [A10] | mW | 0 | Device | REQ-PWR-001, REQ-CLK-002 |
| Digital pipeline and control | Power (production) | 0.4 [A10] | mW | 0 | Device | REQ-PWR-001, REQ-PERF-004 |
| OTP calibration reads | Power (production) | 0.1 [A10] | mW | 0 | Device | REQ-PWR-001, REQ-MEM-005 |
| I2C and IO pads | Power (production) | 0.2 [A10] | mW | 0 | Device | REQ-PWR-001, REQ-IF-001 |
| Leakage | Power (production) | 0.05 [A10] | mW | 0 | Device | REQ-PWR-001 |

Arithmetic: 1.5 + 1 + 0.5 + 0.1 + 0.4 + 0.1 + 0.2 + 0.05 = 3.85 mW ≤ 5 − 20% = 4 mW. Sanity check: the 8x8 reference part draws about 15 mW including its sensor die (BM-03) [S15].

### Idle power (production)

Idle: front end and ADC powered down, bias kept warm, main oscillator running, digital clocks gated, results readable over I2C [A11].

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Device | Idle power (production) | 0.5 [A11] | mW | 10% [A11] | — | REQ-PWR-003 |
| Bias, reference, regulator and reset | Idle power (production) | 0.2 [A11] | mW | 0 | Device | REQ-PWR-003 |
| Oscillators and wake timer | Idle power (production) | 0.1 [A11] | mW | 0 | Device | REQ-PWR-003 |
| Digital pipeline and control | Idle power (production) | 0.1 [A11] | mW | 0 | Device | REQ-PWR-003 |
| I2C and IO pads | Idle power (production) | 0.05 [A11] | mW | 0 | Device | REQ-PWR-003, REQ-IF-001 |

Arithmetic [A11]: 0.2 + 0.1 + 0.1 + 0.05 = 0.45 mW ≤ 0.5 − 10% = 0.45 mW.

### Retention power (production)

Sleep with state kept: front end, ADC, main oscillator and main regulator off; retained registers, low-power wake oscillator, wake timer and I2C address match on an always-on domain [A12].

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Device | Retention power (production) | 20 [S1] | µW | 15% [A12] | — | REQ-PWR-002 |
| Wake oscillator and timer | Retention power (production) | 3 [A12] | µW | 0 | Device | REQ-PWR-002, REQ-CLK-003 |
| Retained registers, 984 bits | Retention power (production) | 2 [A12] | µW | 0 | Device | REQ-PWR-002, REQ-MEM-006 |
| Always-on logic and I2C address match | Retention power (production) | 5 [A12] | µW | 0 | Device | REQ-PWR-002, REQ-PWR-004 |
| Always-on regulator quiescent | Retention power (production) | 5 [A12] | µW | 0 | Device | REQ-PWR-002 |
| IO leakage | Retention power (production) | 1 [A12] | µW | 0 | Device | REQ-PWR-002 |

Arithmetic [A12]: 3 + 2 + 5 + 5 + 1 = 16 µW ≤ 20 − 15% = 17 µW.

### Duty-cycle average power (production)

One frame per second with sleep between frames; each child is its state's power cap times its share of the second [A13]. Confirms the requirements engineer's A4 (0.6 mW).

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Average at 1 frame/s | Duty-cycle average power (production) | 600 [S1] | µW | 50 [A13] | — | REQ-PWR-005 |
| Active frame, 100 ms at 5 mW | Duty-cycle average power (production) | 500 [A13] | µW | 0 | Average at 1 frame/s | REQ-PWR-005, REQ-PWR-001 |
| Wake, 5 ms at 5 mW | Duty-cycle average power (production) | 25 [A13] | µW | 0 | Average at 1 frame/s | REQ-PWR-005, REQ-PWR-004 |
| Sleep, 895 ms at 20 µW | Duty-cycle average power (production) | 17.9 [A13] | µW | 0 | Average at 1 frame/s | REQ-PWR-005, REQ-PWR-002 |

Arithmetic: 0.1 × 5000 + 0.005 × 5000 + 0.895 × 20 = 500 + 25 + 17.9 = 542.9 µW ≤ 600 − 50 = 550 µW. With the active block total of 3.85 mW instead of the 5 mW cap, the average would be 0.105 × 3850 + 17.9 = 422.2 µW [A13].

### Transition latency (production)

Serial steps of each entry and exit path [A14]; power-state-spec copies the roots. Confirms the requirements engineer's A3 (wake to first I2C read within 5 ms). The sleep exit ends at the first I2C read, which returns the retained results of the last frame, not at the first new frame.

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Enter idle | Idle entry latency (production) | 200 [A14] | µs | 10% [A14] | — | REQ-PWR-003 |
| Finish conversion and store results | Idle entry latency (production) | 20 [A14] | µs | 0 | Enter idle | REQ-PWR-003 |
| Power down front end and ADC | Idle entry latency (production) | 100 [A14] | µs | 0 | Enter idle | REQ-PWR-003 |
| Leave idle | Idle exit latency (production) | 2000 [A14] | µs | 10% [A14] | — | REQ-PWR-003 |
| Power up front end and ADC | Idle exit latency (production) | 500 [A14] | µs | 0 | Leave idle | REQ-PWR-003 |
| Front-end settling | Idle exit latency (production) | 1000 [A14] | µs | 0 | Leave idle | REQ-PWR-003, REQ-PERF-009 |
| Enter sleep | Sleep entry latency (production) | 1000 [A14] | µs | 10% [A14] | — | REQ-PWR-003 |
| Abort conversion and store results | Sleep entry latency (production) | 20 [A14] | µs | 0 | Enter sleep | REQ-PWR-003 |
| Power down front end and ADC | Sleep entry latency (production) | 100 [A14] | µs | 0 | Enter sleep | REQ-PWR-003 |
| Switch to wake oscillator | Sleep entry latency (production) | 100 [A14] | µs | 0 | Enter sleep | REQ-PWR-003 |
| Gate main regulator | Sleep entry latency (production) | 100 [A14] | µs | 0 | Enter sleep | REQ-PWR-003 |
| Wake from sleep | Sleep exit latency (production) | 5000 [S1] | µs | 10% [A14] | — | REQ-PWR-004 |
| Main regulator ramp | Sleep exit latency (production) | 1000 [A14] | µs | 0 | Wake from sleep | REQ-PWR-004 |
| Main oscillator start | Sleep exit latency (production) | 500 [A14] | µs | 0 | Wake from sleep | REQ-PWR-004, REQ-CLK-002 |
| Release digital and ready I2C | Sleep exit latency (production) | 100 [A14] | µs | 0 | Wake from sleep | REQ-PWR-004, REQ-IF-001 |
| Supply removed by host | Off entry latency (production) | 0 [A14] | µs | 0 | — | REQ-PWR-003 |
| Power on from off | Off exit latency (production) | 10000 [A14] | µs | 10% [A14] | — | REQ-PWR-003 |
| Supply ramp and power-on reset | Off exit latency (production) | 2000 [A14] | µs | 0 | Power on from off | REQ-PWR-003 |
| Main oscillator start | Off exit latency (production) | 500 [A14] | µs | 0 | Power on from off | REQ-PWR-003 |
| Load trims from OTP | Off exit latency (production) | 1000 [A14] | µs | 0 | Power on from off | REQ-PWR-003, REQ-MEM-005 |
| Default configuration and ready I2C | Off exit latency (production) | 100 [A14] | µs | 0 | Power on from off | REQ-PWR-003, REQ-IF-001 |

Arithmetic [A14]: idle entry 20 + 100 = 120 ≤ 180 µs; idle exit 500 + 1000 = 1500 ≤ 1800 µs; sleep entry 20 + 100 + 100 + 100 = 320 ≤ 900 µs; sleep exit 1000 + 500 + 100 = 1600 ≤ 4500 µs; off exit 2000 + 500 + 1000 + 100 = 3600 ≤ 9000 µs.

### Frame time (production)

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Frame period at 10 frames/s | Frame time (production) | 100 [S2] | ms | 10% [A15] | — | REQ-PERF-004, REQ-CLK-002 |
| Convert 64 pixels | Frame time (production) | 80 [A15] | ms | 0 | Frame period at 10 frames/s | REQ-PERF-004, REQ-PERF-009, REQ-IF-008 |
| Convert die temperature | Frame time (production) | 1.25 [A15] | ms | 0 | Frame period at 10 frames/s | REQ-IF-008 |
| Calibration and analytics | Frame time (production) | 2 [A15] | ms | 0 | Frame period at 10 frames/s | REQ-PERF-004 |
| Results update and interrupt | Frame time (production) | 0.1 [A15] | ms | 0 | Frame period at 10 frames/s | REQ-IF-002 |

Arithmetic: 64 × 1.25 = 80 ms; 80 + 1.25 + 2 + 0.1 = 83.35 ms ≤ 100 − 10% = 90 ms. The 20 frames/s option (REQ-PERF-014, Could) halves the per-pixel conversion time and is not budgeted here.

### Area (production)

Die area at the GF180MCU reference node [A16]. **The root is 16 mm² (4 × 4 mm), the user's cap of 2026-12-15 (ADR-0003, Accepted)** [A17]. The estimate stays at 5.0 mm², so the cap leaves 8.6 mm² of reserve after the 15% margin. The SRS row REQ-AREA-003 carries the same 16 mm² cap.

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Die | Area (production) | 16 [A17] | mm² | 15% [A17] | — | REQ-AREA-003 |
| Digital pipeline and control, 10 kGE | Area (production) | 0.22 [A16] [S10] [S13] | mm² | 0 | Die | REQ-AREA-003, REQ-PERF-004 |
| Working storage, 4096 bits | Area (production) | 0.54 [A16] [S10] [S13] | mm² | 0 | Die | REQ-AREA-003, REQ-MEM-004 |
| OTP calibration store | Area (production) | 0.25 [A16] | mm² | 0 | Die | REQ-AREA-003, REQ-MEM-005 |
| Analog front end | Area (production) | 0.6 [A16] | mm² | 0 | Die | REQ-AREA-003, REQ-IF-008 |
| ADC, 16-bit | Area (production) | 0.4 [A16] | mm² | 0 | Die | REQ-AREA-003, REQ-NUM-004 |
| Bias, reference, regulator and reset | Area (production) | 0.25 [A16] | mm² | 0 | Die | REQ-AREA-003, REQ-PWR-006 |
| Oscillators and wake timer | Area (production) | 0.1 [A16] | mm² | 0 | Die | REQ-AREA-003, REQ-CLK-002 |
| IO ring and seal ring | Area (production) | 2.64 [A16] [S11] | mm² | 0 | Die | REQ-AREA-003, REQ-IF-001, REQ-IF-008 |

Arithmetic: logic 10000 GE × 10.976 µm² ÷ 0.5 = 0.2195 mm² [S10][S13]; storage 4096 bits × 6 GE × 10.976 µm² ÷ 0.5 = 0.5395 mm² [A16]; core 0.22 + 0.54 + 0.25 + 0.6 + 0.4 + 0.25 + 0.1 = 2.36 mm². Core-limited edge √2.36 + 2 × 0.35 = 1.536 + 0.7 = 2.236 mm [S11]; pad-limited edge for 74 pads ⌈74 ÷ 4⌉ × 0.075 + 2 × 0.355 = 1.425 + 0.71 = 2.135 mm [S11][A16]. The core limit decides: die 2.236² = 5.0 mm², so the IO and seal ring is 5.0 − 2.36 = 2.64 mm². Leaves 5.0 ≤ 16 − 15% = 13.6 mm². At a 4 mm edge the pad ring could hold ⌈(4 − 0.71) ÷ 0.075⌉ per side, so pads never limit a die at the cap [S11][A16]. Two GF180MCU `sram256x8` macros (431.86 × 340.88 µm each [S12], 0.294 mm² for 4096 bits before halo) would save about 0.2 mm² of storage. That saving is kept as reserve, not taken.

### Working storage (production)

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Working storage | Working storage (production) | 4096 [S1] | bit | 10% [A18] | — | REQ-MEM-004 |
| Frame store | Working storage (production) | 768 [S1] | bit | 0 | Working storage | REQ-MEM-004 |
| Background store | Working storage (production) | 768 [S1] | bit | 0 | Working storage | REQ-MEM-004 |
| Per-pixel history frame | Working storage (production) | 768 [S1] [A19] | bit | 0 | Working storage | REQ-MEM-004, REQ-PERF-011 |
| Alarm history | Working storage (production) | 192 [A4] | bit | 0 | Working storage | REQ-MEM-004, REQ-PERF-010 |
| Pipeline working registers | Working storage (production) | 66 [A4] | bit | 0 | Working storage | REQ-MEM-004 |
| Configuration and status registers | Working storage (production) | 320 [A5] | bit | 0 | Working storage | REQ-MEM-004, REQ-IF-004 |

Arithmetic [S1][A4][A5][A18]: 768 + 768 + 768 + 192 + 66 + 320 = 2882 bits ≤ 4096 − 409.6 = 3686.4 bits.

### Calibration store (production)

Confirms the requirements engineer's A9: 512 bits beyond the 2048 pixel-coefficient bits hold 448 allocated bits [A18].

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| OTP calibration store | Calibration store (production) | 2560 [S1] | bit | 64 [A18] | — | REQ-MEM-005 |
| Pixel offset and gain coefficients | Calibration store (production) | 2048 [S1] | bit | 0 | OTP calibration store | REQ-MEM-005, REQ-MEM-003 |
| Ambient sensor coefficients | Calibration store (production) | 32 [A18] | bit | 0 | OTP calibration store | REQ-MEM-005, REQ-IF-008 |
| ADC gain and offset | Calibration store (production) | 32 [A18] | bit | 0 | OTP calibration store | REQ-MEM-005, REQ-NUM-004 |
| Linearisation table | Calibration store (production) | 256 [A18] | bit | 0 | OTP calibration store | REQ-MEM-005, REQ-PERF-008 |
| Die-type and gain-table selector | Calibration store (production) | 16 [A18] | bit | 0 | OTP calibration store | REQ-MEM-005, REQ-IF-010 |
| Analog trims | Calibration store (production) | 32 [A18] | bit | 0 | OTP calibration store | REQ-MEM-005, REQ-CLK-002 |
| Device identifier | Calibration store (production) | 64 [A18] | bit | 0 | OTP calibration store | REQ-MEM-005 |
| Check code | Calibration store (production) | 16 [A18] | bit | 0 | OTP calibration store | REQ-MEM-005 |

Arithmetic: 2048 + 32 + 32 + 256 + 16 + 32 + 64 + 16 = 2496 bits ≤ 2560 − 64 = 2496 bits. REQ-MEM-005 is a minimum, so the root is the capacity provided. An OTP macro would likely come in a power-of-two size above it [A18].

### Retained state (production)

Confirms the requirements engineer's A10 for REQ-MEM-006: 984 bits retained within the 1100-bit row [A18].

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Retained in sleep | Retained state (production) | 1100 [S1] | bit | 10% [A18] | — | REQ-MEM-006 |
| Background store | Retained state (production) | 768 [S1] | bit | 0 | Retained in sleep | REQ-MEM-006 |
| Configuration registers | Retained state (production) | 140 [A5] | bit | 0 | Retained in sleep | REQ-MEM-006, REQ-SEC-002 |
| Status and result registers | Retained state (production) | 76 [A5] | bit | 0 | Retained in sleep | REQ-MEM-006, REQ-PWR-004 |

Arithmetic: 768 + 140 + 76 = 984 bits ≤ 1100 − 110 = 990 bits. The frame store, the per-pixel history and the alarm history are not retained; they refill within 1 s of wake at 10 frames/s [S2].

### Host readout time (production)

| Block | Metric | Budget | Unit | Margin | Parent | Req |
| --- | --- | --- | --- | --- | --- | --- |
| Read 132 bytes at 400 kHz | Host readout time (production) | 5000 [S1] | µs | 10% [A9] | — | REQ-PERF-012 |
| Address and pointer phase | Host readout time (production) | 100 [A9] [S16] | µs | 0 | Read 132 bytes at 400 kHz | REQ-PERF-012, REQ-IF-001 |
| Data, 132 bytes | Host readout time (production) | 3000 [A9] [S16] | µs | 0 | Read 132 bytes at 400 kHz | REQ-PERF-012, REQ-IF-003 |
| Stop and bus free | Host readout time (production) | 10 [A9] [S16] | µs | 0 | Read 132 bytes at 400 kHz | REQ-PERF-012 |

Arithmetic [A9]: as in the pilot tree, 100 + 3000 + 10 = 3110 µs ≤ 4500 µs.

## 4. Technology anchors

Checked against the as-of date 2026-12-15: every anchor was read on or before it.

| Anchor | Value | Used for | Source |
| --- | --- | --- | --- |
| Sky130 NAND2, `sky130_fd_sc_hd__nand2_1` | 1.38 × 2.72 µm = 3.7536 µm² [S4] | Pilot logic leaves, GE to µm² | PDK cell LEF |
| Sky130 flip-flop, `sky130_fd_sc_hd__dfxtp_1` | 7.36 × 2.72 µm = 20.0192 µm² [S5] | Pilot storage leaves | PDK cell LEF |
| Sky130 mux, `sky130_fd_sc_hd__mux2_1` | 4.14 × 2.72 µm = 11.2608 µm² [S6] | Write-enable mux of configuration bits | PDK cell LEF |
| Sky130 core supply | 1.8 V [S9] | Pilot power leaves | PDK documentation |
| Tiny Tapeout Sky130 single tile | about 167 × 108 µm [S8] | Tile count | Shuttle template |
| Tiny Tapeout Sky130 3x2, 4x2 and 8x2 block outlines | 508.76 × 225.76 µm, 682.64 × 225.76 µm and 1378.16 × 225.76 µm [S3] | Pilot area root, tile fit | Shuttle tools' block outlines |
| Tiny Tapeout flip-flop rule of thumb | about 320 flip-flops per tile [S7] | Cross-check of the tile recommendation | Shuttle memory page |
| Planned utilisation | 60% [A2] (flow default 50% [S13]) | Pilot root margin | Assumption |
| SRAM macros on the pilot | none; registers only (REQ-MEM-001) [S1] | — | SRS |
| Pilot IO cells | not needed: the shuttle provides the pads [A21] | — | Assumption |
| GF180MCU NAND2, 7-track | 2.8 × 3.92 µm = 10.976 µm² [S10] | Production logic and storage leaves (reference node) | PDK cell LEF |
| GF180MCU IO cell and corner | 75 × 350 µm (est.), corner 355 × 355 µm (est.) [S11] | Production IO ring and die edge | PDK IO documentation |
| GF180MCU SRAM `sram256x8m8wm1` | 431.86 × 340.88 µm [S12] | Alternative to register working storage | PDK SRAM IP LEF |
| OTP, front end, ADC, references, oscillators | no open anchor; Low-confidence estimates [A16] | Production analog and OTP leaves | Assumption (new risk proposed to the program manager) |

## 5. Roll-up summary

Output of `budget_rollup.py ppa-budget.md --srs srs.md` on 2026-12-15:

```text
PPA budget roll-up: docs/product-research/requirements/ppa-budget.md
Area (pilot) [µm²]
  ✓ Pilot die, 8x2 block: allocated 64692.1 of 186680.04 available (budget 311133.4, margin 124453.36), headroom 121987.94
Power (pilot) [mW]
  ✓ Pilot core: allocated 0.75 of 0.8 available (budget 1, margin 0.2), headroom 0.05
Idle power (pilot) [mW]
  ✓ Pilot core: allocated 0.27 of 0.27 available (budget 0.3, margin 0.03), headroom 0
Pixel-state storage (pilot) [bit]
  ✓ Pixel state: allocated 1794 of 1843.2 available (budget 2048, margin 204.8), headroom 49.2
Configuration and status registers (pilot) [bit]
  ✓ Register file: allocated 216 of 288 available (budget 320, margin 32), headroom 72
Frame cycles (pilot) [cycles]
  ✓ One frame, WL-15: allocated 75000 of 80000 available (budget 100000, margin 20000), headroom 5000
SPI traffic (pilot) [kbit/s]
  ✓ SPI link at its 1 MHz minimum: allocated 36.16 of 500 available (budget 1000, margin 500), headroom 463.84
Host readout time (pilot) [µs]
  ✓ Read 132 bytes at 400 kHz: allocated 3110 of 4500 available (budget 5000, margin 500), headroom 1390
Power (production) [mW]
  ✓ Device: allocated 3.85 of 4 available (budget 5, margin 1), headroom 0.15
Idle power (production) [mW]
  ✓ Device: allocated 0.45 of 0.45 available (budget 0.5, margin 0.05), headroom 0
Retention power (production) [µW]
  ✓ Device: allocated 16 of 17 available (budget 20, margin 3), headroom 1
Duty-cycle average power (production) [µW]
  ✓ Average at 1 frame/s: allocated 542.9 of 550 available (budget 600, margin 50), headroom 7.1
Idle entry latency (production) [µs]
  ✓ Enter idle: allocated 120 of 180 available (budget 200, margin 20), headroom 60
Idle exit latency (production) [µs]
  ✓ Leave idle: allocated 1500 of 1800 available (budget 2000, margin 200), headroom 300
Sleep entry latency (production) [µs]
  ✓ Enter sleep: allocated 320 of 900 available (budget 1000, margin 100), headroom 580
Sleep exit latency (production) [µs]
  ✓ Wake from sleep: allocated 1600 of 4500 available (budget 5000, margin 500), headroom 2900
Off exit latency (production) [µs]
  ✓ Power on from off: allocated 3600 of 9000 available (budget 10000, margin 1000), headroom 5400
Frame time (production) [ms]
  ✓ Frame period at 10 frames/s: allocated 83.35 of 90 available (budget 100, margin 10), headroom 6.65
Area (production) [mm²]
  ✓ Die: allocated 5 of 13.6 available (budget 16, margin 2.4), headroom 8.6
Working storage (production) [bit]
  ✓ Working storage: allocated 2882 of 3686.4 available (budget 4096, margin 409.6), headroom 804.4
Calibration store (production) [bit]
  ✓ OTP calibration store: allocated 2496 of 2496 available (budget 2560, margin 64), headroom 0
Retained state (production) [bit]
  ✓ Retained in sleep: allocated 984 of 990 available (budget 1100, margin 110), headroom 6
Host readout time (production) [µs]
  ✓ Read 132 bytes at 400 kHz: allocated 3110 of 4500 available (budget 5000, margin 500), headroom 1390
Result: PASS (0 errors, 0 warnings)
```

## 6. Answers to the requirements engineer and SRS change requests

**(a) State storage above the 2048-bit pilot cap.** Neither reuse of the background store nor a larger tile only for the history. The pilot rate-of-rise detector works on a 16-entry history of the frame maximum (192 bits) [A4]; the per-pixel history frame stays in production (REQ-MEM-004 has room). Pixel state is 1794 bits ≤ 2048 [A4]. Configuration and status get their own 320-bit cap (section 2). The tile shape changed for area headroom, not for the history: the user booked 8x2 (ADR-0001).

**(b) Requirements-engineer assumptions.**

| SRS assumption | Value | Verdict | Basis in this file |
| --- | --- | --- | --- |
| A1, cycles per frame | 100000 cycles [S1] | Confirmed: 75000 allocated [A8] | Frame cycles (pilot) |
| A3, wake to first I2C read | 5 ms [S1] | Confirmed: 1.6 ms allocated [A14] | Sleep exit latency (production) |
| A4, duty-cycled average | 0.6 mW [S1] | Confirmed: 542.9 µW at the state caps [A13] | Duty-cycle average power (production) |
| A6, pilot core power | 1 mW [S1] | Confirmed: 0.75 mW allocated [A6] | Power (pilot) |
| A7, production die | 4 mm² [S1] | **Replaced: 16 mm² (4 × 4 mm), user decision** [A17]; estimate 5.0 mm² [A16] | Area (production), ADR-0003 |
| A9, calibration store | 2048 + 512 bits [S1] | Confirmed: 448 of 512 bits allocated [A18] | Calibration store (production) |
| A10, configuration bits | about 300 bits [S1] | Confirmed as a cap of 320 bits, 216 allocated [A5] | Configuration and status registers (pilot) |
| A18, operating ambient | −20 to 85 °C [S1] | Confirmed as the production ambient range; not a budget driver, but sleep leakage at 85 °C is the risk to REQ-PWR-002 [A12] | Retention power (production) |

**SRS and PRD rows to change: done.** The requirements engineer and product manager applied every change from both rounds: the pilot 8x2 block (REQ-AREA-001 ≤ 0.1867 mm², REQ-AREA-002 ≤ 16 tiles in 1 slot), the 16 mm² production die cap (REQ-AREA-003), REQ-MEM-001 narrowed to pixel state, REQ-MEM-007 for the register file, REQ-NUM-003 for calibrated pixels and REQ-DBG-003 for production test access [S1]. They are reflected in LIR-PR-SRS, LIR-PR-PRD (PR-024, PR-026), LIR-PR-INTERFACES and LIR-PR-NRE-COST-MODEL. Nothing is left open from this budget.

## Sources

- [S1] `docs/product-research/requirements/srs.md` (LIR-PR-SRS), read 2026-12-15: caps of REQ-PWR-001 (5 mW), REQ-PWR-002 (20 µW), REQ-PWR-004 (5 ms), REQ-PWR-005 (0.6 mW), REQ-PWR-007 (1 mW), REQ-AREA-001, REQ-AREA-002 and REQ-AREA-003 (first read 0.0689 mm², 6 tiles and 4 mm²; at the second read 0.0925 mm², 8 tiles and 6 mm², both superseded by section 6), REQ-MEM-007 (320 bits), REQ-PERF-005 (100000 cycles), REQ-PERF-012 (5 ms, 132 bytes), REQ-MEM-001 to REQ-MEM-006 (2048, 1536, 4096, 2560, 1100 bits; 768-bit history frame), REQ-IF-003 (4 result bytes), REQ-IF-005 (SPI ≥ 1 MHz), and its assumptions A1, A3, A4, A6, A7, A9, A10, A18.
- [S2] `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), read 2026-12-15: WL-04 10 frames/s, WL-13 64 × 12-bit frame and background, WL-15 10 MHz pilot clock and 1000000 cycles per frame.
- [S3] Tiny Tapeout tt-support-tools, `tech/sky130A/tile_sizes.yaml`, accessed 2026-12-14: Sky130 block outlines 3x2 508.76 × 225.76 µm, 4x2 682.64 × 225.76 µm, 6x2 1030.40 × 225.76 µm, 8x2 1378.16 × 225.76 µm. https://github.com/TinyTapeout/tt-support-tools/blob/main/tech/sky130A/tile_sizes.yaml
- [S4] SkyWater `sky130_fd_sc_hd` library, `cells/nand2/sky130_fd_sc_hd__nand2_1.lef` (1.38 × 2.72 µm), accessed 2026-12-14. https://github.com/google/skywater-pdk-libs-sky130_fd_sc_hd/blob/main/cells/nand2/sky130_fd_sc_hd__nand2_1.lef
- [S5] SkyWater `sky130_fd_sc_hd` library, `cells/dfxtp/sky130_fd_sc_hd__dfxtp_1.lef` ("SIZE 7.360000 BY 2.720000"), accessed 2026-12-15. https://github.com/google/skywater-pdk-libs-sky130_fd_sc_hd/blob/main/cells/dfxtp/sky130_fd_sc_hd__dfxtp_1.lef
- [S6] SkyWater `sky130_fd_sc_hd` library, `cells/mux2/sky130_fd_sc_hd__mux2_1.lef` ("SIZE 4.140000 BY 2.720000"), accessed 2026-12-15. https://github.com/google/skywater-pdk-libs-sky130_fd_sc_hd/blob/main/cells/mux2/sky130_fd_sc_hd__mux2_1.lef
- [S7] Tiny Tapeout memory specification ("you can fit about 320 DFFs (40 bytes of memory) in a single tile"; up to 512 latch bits per tile), accessed 2026-12-15. https://tinytapeout.com/specs/memory/
- [S8] Tiny Tapeout Sky130 template `info.yaml` ("A single tile is about 167x108 uM"; shapes 1x1 to 8x2), accessed 2026-12-14. https://github.com/TinyTapeout/ttsky-verilog-template/blob/main/info.yaml
- [S9] SkyWater PDK documentation, foundry-provided standard cell libraries (`sky130_fd_sc_hd` at 1.8 V), accessed 2026-12-14. https://skywater-pdk.readthedocs.io/en/main/contents/libraries/foundry-provided.html
- [S10] GF180MCU 7-track library, `cells/nand2/gf180mcu_fd_sc_mcu7t5v0__nand2_1.lef` (2.8 × 3.92 µm), accessed 2026-12-14. https://github.com/google/globalfoundries-pdk-libs-gf180mcu_fd_sc_mcu7t5v0/blob/main/cells/nand2/gf180mcu_fd_sc_mcu7t5v0__nand2_1.lef
- [S11] GF180MCU PDK documentation, `gf180mcu_fd_io` "2.0 Library Features" (cells 75 × 350 µm est. including the bond pad; corner 355 × 355 µm est.), accessed 2026-12-14. https://gf180mcu-pdk.readthedocs.io/en/latest/IPs/IO/gf180mcu_fd_io/features.html
- [S12] GF180MCU SRAM IP, `gf180mcu_fd_ip_sram__sram256x8m8wm1` LEF (431.86 × 340.88 µm), accessed 2026-12-14. https://github.com/google/globalfoundries-pdk-ip-gf180mcu_fd_ip_sram
- [S13] OpenLane configuration README (FP_CORE_UTIL default 50 percent), accessed 2026-12-14. https://foss-eda-tools.googlesource.com/efabless/openlane/+/HEAD/configuration/README.md
- [S14] `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL), read 2026-12-15: EUR 70 per tile (unverified for digital), TTSKY27a primary and TTSKY27b backup, 4x2 high case of the tile sensitivity, production on a 180 nm-class mixed-signal node with OTP IP.
- [S15] `docs/product-research/competition/benchmarks.md` (LIR-PR-BENCHMARKS), read 2026-12-15: BM-03, Grid-EYE AMG8833 derived supply power about 15 mW including the sensor die (Low).
- [S16] NXP UM10204, "I2C-bus specification and user manual", Rev. 7.0, 2021-10-01: Fast mode up to 400 kbit/s; 9 clock cycles per byte including acknowledge. https://www.nxp.com/docs/en/user-guide/UM10204.pdf
- [S17] Runs of the shuttle-selection `tile_fit.py` on 2026-12-15 against copies of `docs/product-research/concept/tile-fit.toml` with `cell_area_mm2 = 0.064692` (the sum of the pilot area leaves). Estimate mode: 3x2 fits at 93.87%, usable areas 0.0689 (3x2), 0.0925 (4x2) and 0.1396 mm² (6x2) at 60%. Fixed mode `tiles = "8x2"`, 1 slot: capacity 0.1867 mm², fits, headroom 0.1220 mm².

## Assumptions

- [A1] Pilot logic of 5000 GE, split by block: calibration datapath 1500 GE (iterative 16 × 16 multiply-add with a 32-bit accumulator, ambient term, piecewise-linear linearisation), presence and background update 500, streaming labeller and count 800, overheat alarm 300, I2C target 800, SPI master 300, control, frame timer and status 800. Confirms the total of LIR-PR-NRE-COST-MODEL A4; the split is chief-architect judgement. Confidence Low until S5 synthesis.
- [A2] Planned placement utilisation 60%, held as the 40% margin of the pilot area root; it covers routing, tap and fill cells, clock tree and antenna diodes. It is the Tiny Tapeout planning figure of LIR-PR-NRE-COST-MODEL A6, above the 50% flow default [S13]; a congested S10 run may need less.
- [A3] Pixel stores are clock-gated shift registers of `dfxtp_1` flip-flops with no per-bit mux, which fits the strictly sequential pixel order of the pipeline and of I2C readout. Configuration bits are `dfxtp_1` plus a `mux2_1` write enable. Clock-gating cells are left to the margin. Confidence Low; an addressable store would cost more (the 320 flip-flops per tile rule of thumb [S7]).
- [A4] Pilot overheat rate-of-rise on the frame maximum: a 16-entry ring of 12-bit maxima (192 bits) gives windows up to 1.6 s at 10 frames/s. Pipeline working registers: streaming labeller previous-row labels 8 × 3 = 24 bits and parent table 8 × 3 = 24 bits, frame maximum 12 bits and its index 6 bits, 66 bits in total. More than 7 provisional labels saturate the count at 7. The 2114 storage bits of the tile cross-check are 1794 pixel-state bits plus the 320-bit register cap.
- [A5] Register file: thresholds 48 bits (presence 12, two alarm thresholds 24, rate-of-rise 12); count zones 48 bits (4 rectangles × 4 coordinates × 3 bits); mode and control 20 bits (background adaptation rate 4, interrupt enables 3 and polarity 1, result-only mode 1, raw-frame injection 1, frame-rate select 2, address select 1, soft reset 1, sleep request 1, 5 spare); flash base address 24 bits. Configuration 140 bits. Status 76 bits: results 32, zone counts 4 × 3 = 12, frame counter 16, error flags 8, I2C register pointer 8. Cap 320 bits leaves 104 bits for S4 additions.
- [A6] Pilot power, typical corner, 1.8 V, 25 °C, 10 MHz, averaged over a WL-15 run. Pipeline and stores are clock-gated except during the about 7.5% of each frame they run (Frame cycles tree), and SPI pads toggle during reads. Margin 20% because there is no synthesis or power analysis yet. Spreadsheet judgement, Low. Tiny Tapeout projects share the chip supply, so the row is checked by analysis, not by measurement.
- [A7] Pilot idle: clock root buffers, frame timer and I2C target active; everything else gated; same corner as A6; margin 10%. Low.
- [A8] Frame cycles: the SPI clock runs at its 1 MHz minimum, 10 system cycles per SPI clock. Each ADC read takes 24 SPI clocks (8 command and 16 data bits). The flash read is one 32-bit command and address followed by 2048 data bits. Stages are serial with no overlap. Calibration uses an iterative multiplier of 18 cycles per multiply-add, 3 per pixel, plus 10 cycles of overhead per pixel. Margin 20%. Medium for the SPI stages (arithmetic), Low for the compute stages.
- [A9] I2C readout at 400 kHz, so one bit-time is 2.5 µs [S16]. A read has 3 address and pointer bytes plus start and repeated start (29 bit-times), then 132 data bytes at 9 bit-times each. The device does not stretch the clock. Margin 10%. Medium.
- [A10] Production active power split at 3.3 V, typical corner, 25 °C, 10 frames/s. Front end 1.5 mW and 16-bit ADC 1 mW for the REQ-PERF-009 noise floor; references and regulator 0.5; oscillators 0.1; digital 0.4 at 180 nm and 8 MHz; OTP reads 0.1; IO 0.2; leakage 0.05. Margin 20%. Judgement with no analog design behind it, Low (RISK-001).
- [A11] Production idle (front end and ADC off, bias warm, main oscillator on, digital gated): bias 0.2, oscillators 0.1, digital 0.1, IO 0.05 mW; margin 10%. Low.
- [A12] Production sleep at 25 °C typical: wake oscillator and timer 3, retained registers 2, always-on logic 5, always-on regulator 5, IO 1 µW. Margin 15%, held because leakage at the 85 °C top of the ambient range (SRS A18) can several-fold exceed the 25 °C value. Low; a corner-specific sleep cap is for power-state-spec.
- [A13] Duty cycle at 1 frame/s: active 100 ms at the 5 mW cap, wake 5 ms at the 5 mW cap, sleep for the remaining 895 ms at the 20 µW cap. Absolute margin 50 µW. Arithmetic on caps; Medium.
- [A14] Transition steps: regulator ramp 1 ms, main oscillator start 0.5 ms, front-end power-up 0.5 ms and settling 1 ms, OTP trim load 1 ms, power-on reset 2 ms, digital steps 20 to 100 µs. Margins 10%. Off entry is the host removing the supply, so it takes 0 µs on the device side. Low until S5.
- [A15] Production frame timing: 1.25 ms of sigma-delta conversion per pixel and for the die temperature, digital pipeline at an 8 MHz on-chip oscillator (about 12500 cycles without the SPI stages of the pilot). Margin 10%. Low.
- [A16] Production die at the GF180MCU reference node (ADR-0003). Logic 10000 GE (the pilot's 5000 GE plus ADC decimation filter, OTP controller, wake timer and oscillator control) at 50% utilisation [S13]. Storage at 6 GE per flip-flop bit and 50% utilisation. OTP 0.25 mm², front end 0.6, ADC 0.4, references, regulator and reset 0.25, oscillators 0.1 mm²: judgement, no open anchor, Low. IO: 74 pads (66 thermopile-die bond pads for 64 pixels, die temperature and reference, plus VDD, VSS, SDA, SCL, INT, ADDR, a TEST pad and an analog test-bus pad, ADR-0002) at 75 µm pitch, pad height 350 µm and corner 355 µm [S11]. A multiplexed thermopile-die interface would cut the pad count but not the core-limited edge.
- [A17] Production die cap 16 mm² (4 × 4 mm), the user's decision of 2026-12-15 (ADR-0003), replacing SRS A7 (4 mm²) and the chief architect's proposal of 6 mm². Margin 15%. The 5.0 mm² estimate stays the planning value. A die that actually grew to the cap would cut dies per wafer about threefold against 5 mm² and must be re-checked against the USD 7 module cost of REQ-PKG-003 (LIR ASIC about USD 1 in LIR-PR-NRE-COST-MODEL A31). Low.
- [A18] Storage margins 10% at the pilot pixel-state, register-file, production working-storage and retained-state roots. Calibration store margin 64 bits. Calibration contents: ambient coefficients 2 × 16, ADC gain and offset 2 × 16, linearisation table 16 segments × 16 bits, die-type and gain-table selector 16, analog trims (oscillator, bandgap, regulator, front-end gain) 32, device identifier 64, check code 16. The OTP macro size is chosen in S4.
- [A19] Production keeps the per-pixel history frame of SRS A8 (768 bits) as an option for the false-alarm requirement; the pilot does without it (answer (a)).
- [A20] Pilot SPI traffic at 10 frames/s from the A8 bit counts; margin 50% of the 1 MHz minimum link so that one SPI bus serves both chip selects with room for retries.
- [A21] Pilot tile shape 8x2 (16 tiles) in 1 slot, the user's decision of 2026-12-15 (ADR-0001), in place of the chief architect's 4x2 proposal and the 3x2 minimum fit (93.87%). The extra area is reserve for features added later; the root is the 8x2 outline. The shuttle pad ring serves the die, so no IO cells are budgeted.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | chief-architect | First budget from LIR-PR-SRS: pilot trees on a 4x2 Tiny Tapeout block, production trees at the GF180MCU reference node; answers to the requirements engineer's storage and assumption questions; no ECO |
| 0.2 | 2026-12-15 | chief-architect | User decisions applied: pilot area root on the 8x2 outline (16 tiles, ADR-0001 Accepted), production die root 16 mm² (ADR-0003 Accepted); register-file root re-pointed to REQ-MEM-007; SRS and PRD change list for the new caps; test pads named; no ECO |
| 0.3 | 2026-12-15 | chief-architect | G2 review text fixes: REQ-AREA-003 note updated to the 16 mm² SRS value; SRS and PRD change list marked done; pilot frame-maximum history linked to ADR-0005; no number changes; no ECO |
| 1.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
