# System requirements specification: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-SRS | 1.1 | Draft | 2026-12-15 | requirements-engineer |

**Product:** LIR, an eight-by-eight thermopile-array sensor SoC (kind SoC, not an NPU)
**Accountable:** chief-architect
**Inputs:** `docs/product-research/requirements/prd.md` (LIR-PR-PRD), `docs/product-research/concept/mrd.md` (LIR-PR-MRD), `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL)

## 1. Scope and profiles

- **Production** (`[Prod]`): the two-die module of the deferred commercial track: partner thermopile die plus the LIR SoC with on-chip front end and ADC on a commercial mixed-signal node (RISK-001) [S3].
- **Pilot tile** (`[Pilot]`): the digital-only die on Sky130 through Tiny Tapeout TTSKY27a, an 8x2 block of 16 tiles in 1 slot, the user's choice of 2026-12-15 (ADR-0001) [S8]. Thermopile array, front end, ADC and calibration flash are off-chip on a carrier board (RISK-008). It proves the pipeline bit-exact (WL-14, WL-15), not production accuracy, NETD or power.
- **Both** (`[Both]`): a requirement that binds the pilot and production alike (the digital pipeline and the host interface).
- The automotive profile is off, so the SRS has no `SAF` area. The areas `NUM` applies (fixed-point datapath); `REL` and `PKG` carry production rows only.

## 2. Conventions

- `ID` is `REQ-<AREA>-NNN`, unique in this file and never reused. `Title` starts with the scope tag; the subject of the requirement matches it.
- One `shall` per requirement. Numbers carry `[S#]` or `[A#]`; workload conditions come from the `WL-` ID.
- `Priority` is MoSCoW; "won't have this time" items are PRD non-goals (`LIR-PR-PRD`).
- A Rationale that starts with `MVP-scaled:` marks a pilot row set below the market reference on purpose; the MVP-scale section lists them.
- Caps for the PPA budget are the rows REQ-PWR-001, REQ-PWR-002, REQ-AREA-001, REQ-AREA-003, REQ-PERF-004, REQ-PERF-005, REQ-PERF-012, REQ-MEM-001, REQ-MEM-007, REQ-MEM-004, REQ-MEM-005 and REQ-MEM-006; section 5 shows the arithmetic behind the derived ones.
- Related files: `ppa-budget.md`, `power-states.md`, `interfaces.md`, `target-spec-sheet.md` in this folder.

## 3. MVP scale

The MRD declares the first product scaled down from Panasonic Grid-EYE as market reference [S6]. Pilot rows scaled for the MVP:

| Requirement | MVP value | Market reference value | Scale |
| --- | --- | --- | --- |
| REQ-PERF-007 | Pilot accuracy within ±3 °C over 0 to 100 °C [S2] | Typical ±2.5 °C over 0 to 80 °C, high gain, no conditions stated (BM-02) [S5] | Relaxed in the pilot; production holds a ±2.5 °C limit in REQ-PERF-008, equal to the reference typical value and not a parity claim |
| REQ-IF-005 | External ADC over SPI on the carrier board [S2] | Integrated ADC with digital readout [S6] | Removed from the pilot die; production keeps it on-chip in REQ-IF-008 |

## 4. Requirements

### PERF: performance

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-PERF-001 | [Both] Presence detection rate | The device shall set the presence flag for one still seated person at 3 m at 20 to 26 °C ambient on WL-01. | Occupancy control must not switch off an occupied room; serves MR-001. | PR-001 | chief-architect | Must | Detection rate >= 95% on the recorded test set of REQ-PERF-015 [S2] | Simulation | Draft |
| REQ-PERF-002 | [Both] Presence latency | The device shall change the presence flag within 1 s of a person entering the field of view at 10 frames/s on WL-02. | Lighting and ventilation react before a person notices; serves MR-001. | PR-002 | chief-architect | Must | Latency from entry to flag or interrupt change <= 1 s [S2] | Simulation | Draft |
| REQ-PERF-003 | [Both] Exact people count | The device shall report the exact count for 0 to 5 people at ceiling mount 2.5 to 3 m on WL-03. | Space planning needs the count; serves MR-002. | PR-003 | chief-architect | Must | Exact-count rate >= 90% on the recorded test set of REQ-PERF-015 [S2] | Simulation | Draft |
| REQ-PERF-004 | [Both] On-chip frame rate | The device shall process the calibration, presence and count pipeline at 10 frames/s on WL-04. | A walking person crosses the view in a few seconds; serves MR-002. | PR-004 | chief-architect | Must | Frames processed on-chip >= 10 frames/s [S2] | Simulation | Draft |
| REQ-PERF-005 | [Pilot] Pilot cycles per frame | The pilot tile shall complete the pipeline for one 8x8 frame in at most 100000 cycles at a 10 MHz clock on WL-15. | One million cycles are available per frame at 10 frames/s [S2]; a cap of one tenth leaves margin; serves MR-002. | PR-025 | chief-architect | Should | Cycles per frame <= 100000 [A1] and frames processed >= 10 frames/s at 10 MHz [S2] | Simulation | Draft |
| REQ-PERF-006 | [Pilot] Pilot bit-exact pipeline | The pilot tile shall reproduce the calibrated frames, flags and counts of the Python golden model on WL-14. | The pilot proves the pipeline before production; serves MR-001, MR-002, MR-003. | PR-024 | chief-architect | Must | Bit-exact agreement on 100% of 1000 recorded frames [S2] | Simulation | Draft |
| REQ-PERF-007 | [Pilot] Pilot frame accuracy | The pilot tile shall output the calibrated frame within ±3 °C over 0 to 100 °C when fed by the carrier-board sensor and ADC on WL-05. | MVP-scaled: market reference ±2.5 °C over 0 to 80 °C [S5]; pilot accuracy is set by the external sensor and ADC; serves MR-003. | PR-005 | chief-architect | Must | Absolute error <= 3 °C against a reference blackbody [S2] | Test | Draft |
| REQ-PERF-008 | [Prod] Production frame accuracy | The production device shall output the calibrated frame within ±2.5 °C over 0 to 80 °C on WL-16. | A limit equal to the typical value the 8x8 reference part publishes (BM-02), so a swap should not degrade the product; not a parity claim, because a limit and a typical value differ, and Melexis publishes better pixel accuracy (BM-28, BM-29) [S5]; serves MR-003, MR-014. | PR-006 | chief-architect | Must | Absolute error <= 2.5 °C against a reference blackbody [S2] | Test | Draft |
| REQ-PERF-009 | [Prod] Production noise floor | The production device shall reach a noise-equivalent temperature difference of at most 0.25 K at 10 frames/s on WL-06. | A seated person gives about 1 K contrast, so 0.25 K keeps a signal-to-noise ratio of about 4 [S2]; set from the job, not from competitors: the reference part publishes 0.16 K typ at 10 frames/s (BM-22) and MLX90642 0.179 K restated (BM-10), both lower than this target [S5]; serves MR-009. | PR-015 | chief-architect | Should | NETD <= 0.25 K at 10 frames/s over a uniform blackbody [S2] | Test | Draft |
| REQ-PERF-010 | [Both] Overheat alarm latency | The device shall raise the alarm flag and the hottest-pixel index within 1 s of an object crossing the threshold on WL-07. | Protective switch-off must be quick; serves MR-004. | PR-007 | chief-architect | Must | Latency from threshold crossing to alarm <= 1 s [S2] | Simulation | Draft |
| REQ-PERF-011 | [Both] Overheat false alarms | The device shall raise no more than 1 false overheat alarm per 1000 h of normal appliance operation on WL-08. | A nuisance alarm erodes trust; serves MR-004. | PR-008 | chief-architect | Must | False alarms <= 1 per 1000 h over a recorded set of normal appliance cycles [S2] | Analysis | Draft |
| REQ-PERF-012 | [Both] Host readout time | The device shall return the 128-byte frame and 4 result bytes within 5 ms at 400 kHz I2C on WL-12. | Frames and results are read in a few milliseconds; serves MR-005. | PR-010 | chief-architect | Must | Readout time of 132 bytes <= 5 ms [S2] | Simulation | Draft |
| REQ-PERF-013 | [Both] Swipe direction | The device shall report a left or right swipe of a hand at 0.1 to 0.3 m on WL-09. | The same frame pipeline serves a touchless swipe at no hardware cost; serves MR-013. | PR-019 | chief-architect | Could | Direction accuracy >= 90% [S2] | Simulation | Draft |
| REQ-PERF-014 | [Prod] Fast readout option | The production device shall offer a frame-rate option of 20 frames/s on WL-04. | Fast-moving scenes need more frames per pixel crossing; serves MR-017. | PR-023 | chief-architect | Could | Frames processed on-chip >= 20 frames/s [A2] in the option | Analysis | Draft |
| REQ-PERF-015 | [Both] Recorded test set | The device shall be verified on a recorded set of at least 1000 raw 8x8 frames covering empty rooms, 1 to 5 people and a hot object. | The published rates need a recorded set; serves MR-015. | PR-020 | chief-architect | Should | Set size >= 1000 frames [S2] with ground-truth labels per frame | Inspection | Draft |

### PWR: power

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-PWR-001 | [Prod] Average power | The production device shall draw no more than 5 mW averaged over a run at 10 frames/s from a 3.3 V supply, sensor die excluded, on WL-10. | A battery-powered ceiling node needs a low average; serves MR-008. | PR-013 | chief-architect | Should | Average SoC power <= 5 mW [S2] | Analysis | Draft |
| REQ-PWR-002 | [Prod] Sleep power | The production device shall draw no more than 20 µW in the sleep state with its retained state kept on WL-11. | Duty-cycled nodes spend most time asleep; serves MR-008. | PR-014 | chief-architect | Should | Sleep power <= 20 µW [S2] | Analysis | Draft |
| REQ-PWR-003 | [Prod] Power states | The production device shall provide the active, idle, sleep and off states defined in `power-states.md`. | Defines what each state keeps and how it wakes; serves MR-008. | PR-014 | chief-architect | Should | pass: `power-states.md` lists the four states with power, entry and exit latency and wake sources | Inspection | Draft |
| REQ-PWR-004 | [Prod] Wake latency | The production device shall answer its first I2C read within 5 ms of a wake event from the sleep state. | The host must not wait long after the wake timer or an I2C access; serves MR-008. | PR-014 | chief-architect | Should | Wake-to-ready time <= 5 ms [A3] | Test | Draft |
| REQ-PWR-005 | [Prod] Duty-cycled average power | The production device shall average no more than 0.6 mW at 1 frame/s with sleep between frames, sensor die excluded. | A small battery needs a sub-milliwatt average; serves MR-008. | PR-013, PR-014 | chief-architect | Could | Average power <= 0.6 mW [A4] from the duty-cycle sum in section 5 | Analysis | Draft |
| REQ-PWR-006 | [Prod] Supply voltage | The production device shall operate from a 3.3 V supply with a tolerance of ±10%. | The reference sensors use 3.3 V and WL-10 is stated at 3.3 V [S2][S5]; serves MR-005. | PR-009 | chief-architect | Should | pass: all functional requirements hold from 2.97 V to 3.63 V [A5] | Test | Draft |
| REQ-PWR-007 | [Pilot] Pilot core power | The pilot tile shall draw no more than 1 mW from the 1.8 V core supply at a 10 MHz clock while running WL-15. | The pilot is not judged on power; the cap bounds the dev-kit supply and shows no gross activity error; serves MR-008. | PR-025 | chief-architect | Could | Core power <= 1 mW [A6] | Analysis | Draft |

### AREA: area

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-AREA-001 | [Pilot] Pilot cell area | The pilot tile shall have a standard-cell area of at most 0.1867 mm2. | 0.1867 mm2 is the usable area of an 8x2 block at 60% utilisation; the budget estimate is 0.0647 mm2 (ADR-0001, LIR-PR-PPA-BUDGET) [S8]; serves MR-006. | PR-026 | chief-architect | Should | Synthesised cell area <= 0.1867 mm2 [S8] | Analysis | Draft |
| REQ-AREA-002 | [Pilot] Pilot tile count | The pilot tile shall occupy no more than 16 Tiny Tapeout tiles in an 8x2 block in 1 slot. | User choice (2026-12-15): room for later features; about EUR 560 more than a 4x2 block (ADR-0001) [S8]; serves MR-006. | PR-026 | chief-architect | Should | Tiles booked <= 16 [S8] | Inspection | Draft |
| REQ-AREA-003 | [Prod] Production die area | The production device shall have a die area of at most 16 mm2 (4 x 4 mm). | User choice (2026-12-15); the budget estimate is 5.0 mm2 on the GF180MCU reference node and the die is a small share of the USD 7 unit cost of REQ-PKG-003 (ADR-0003, LIR-PR-PPA-BUDGET) [S8]; serves MR-006. | PR-011 | chief-architect | Should | Die area <= 16 mm2 [S8] | Analysis | Draft |

### MEM: memory

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-MEM-001 | [Pilot] Pilot pixel-state storage | The pilot tile shall hold no more than 2048 bits of pixel-state storage (frame, background, alarm history, pipeline working registers) in registers with no SRAM macro on WL-13. | Coefficients stream from external flash so the design fits the tiles (RISK-007); the pilot overheat path keeps a 16-entry frame-maximum history of 192 bits, 1794 bits in total (LIR-PR-PPA-BUDGET) [S8]; serves MR-006. | PR-026 | chief-architect | Should | Pixel-state bits <= 2048 [S2] | Analysis | Draft |
| REQ-MEM-002 | [Pilot] Frame and background store | The pilot tile shall store one current frame and one background frame of 64 pixels of 12 bits each on WL-13. | The presence and count pipeline needs a background store; serves MR-001. | PR-026 | chief-architect | Should | Storage = 1536 bits (64 x 12 x 2) [S2] | Inspection | Draft |
| REQ-MEM-003 | [Pilot] Streamed coefficients | The pilot tile shall read 64 x 2 calibration coefficients of 16 bits from external SPI flash once per frame on WL-05. | Keeps the pilot inside its on-chip state cap; serves MR-003. | PR-005 | chief-architect | Must | Coefficients read per frame = 128 of 16 bits [S2] | Simulation | Draft |
| REQ-MEM-004 | [Prod] Production working storage | The production device shall hold no more than 4096 bits of working storage for the frame, background, history frame and configuration. | Frame and background take 1536 bits [S2] and the overheat history frame 768 bits [A8]; a cap of 4096 bits leaves margin for configuration; serves MR-004. | PR-007 | chief-architect | Should | Working storage <= 4096 bits [A8] | Analysis | Draft |
| REQ-MEM-005 | [Prod] Calibration store | The production device shall hold at least 2560 bits of on-chip non-volatile calibration data. | 64 x 2 coefficients of 16 bits take 2048 bits [S2], plus ambient and ADC coefficients [A9]; serves MR-003, MR-014. | PR-006 | chief-architect | Must | Non-volatile capacity >= 2560 bits [A9] | Inspection | Draft |
| REQ-MEM-006 | [Prod] Retained state in sleep | The production device shall retain at least 1100 bits of state in the sleep state. | Background frame of 768 bits plus about 300 configuration bits [A10], so wake needs no re-learning; serves MR-008. | PR-014 | chief-architect | Should | Retained bits >= 1100 [A10] | Inspection | Draft |
| REQ-MEM-007 | [Pilot] Pilot configuration and status registers | The pilot tile shall hold no more than 320 bits of configuration and status registers in registers with no SRAM macro. | Thresholds, zones, mode bits, flash base address, results and counters take 216 bits (LIR-PR-PPA-BUDGET) [S8]; serves MR-010. | PR-016 | chief-architect | Should | Configuration and status bits <= 320 [S8] | Analysis | Draft |

### NUM: numerics

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-NUM-001 | [Both] Fixed-point datapath | The device shall compute calibration, presence and count in 16-bit fixed point. | The pipeline precision of the workload catalogue; serves MR-001, MR-002, MR-003. | PR-024 | chief-architect | Must | pass: every WL-01 to WL-05 datapath word is 16-bit fixed point [S2] | Inspection | Draft |
| REQ-NUM-002 | [Both] Frame output resolution | The device shall output each calibrated pixel in steps of 0.25 °C. | A step finer than the accuracy keeps quantisation out of the error; serves MR-003. | PR-005, PR-006 | chief-architect | Must | Output step = 0.25 °C [S2] | Inspection | Draft |
| REQ-NUM-003 | [Pilot] Pixel word width | The pilot tile shall store each calibrated or background pixel as a 12-bit word. | Raw 16-bit ADC words pass through and are not stored (ADR-0004); matches the pixel-state cap of REQ-MEM-001; serves MR-006. | PR-026 | chief-architect | Should | Stored pixel width = 12 bits [S2] | Inspection | Draft |
| REQ-NUM-004 | [Prod] ADC resolution | The production device shall convert each pixel with a 16-bit ADC. | Needed for NETD on WL-06; serves MR-009. | PR-015 | chief-architect | Should | ADC resolution >= 16 bits [S2] | Inspection | Draft |

### IF: interfaces

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-IF-001 | [Both] I2C target | The device shall provide an I2C target that runs at 400 kHz Fast mode. | Drop-in for hosts built for the existing 8x8 sensors; serves MR-005. | PR-009 | requirements-engineer | Must | pass: a host reads frame and results at 400 kHz [S2] with no bus error | Test | Draft |
| REQ-IF-002 | [Both] Interrupt pin | The device shall provide one interrupt output that asserts on a presence, count or alarm event. | The host sleeps until an event; serves MR-005. | PR-009 | requirements-engineer | Must | Interrupt asserts within 1 frame period of the event; polarity set by a register bit [S2] | Simulation | Draft |
| REQ-IF-003 | [Both] Register map | The device shall expose the 128-byte frame and 4 result bytes (presence, count, alarm and hottest-pixel index) as I2C registers. | One read of 132 bytes gives frame and results [S2]; serves MR-005. | PR-009, PR-010 | requirements-engineer | Must | Map holds 128 frame bytes and 4 result bytes [S2] | Inspection | Draft |
| REQ-IF-004 | [Both] Host-set thresholds | The device shall let a host set the presence threshold, up to 4 count zones and 2 alarm thresholds by register write. | Hosts tune sensing without new firmware in the sensor; serves MR-010. | PR-016 | requirements-engineer | Should | Zones <= 4 [A11]; thresholds = 2 [S2]; the next frame uses a new value | Test | Draft |
| REQ-IF-005 | [Pilot] Pilot ADC link | The pilot tile shall read 64 raw pixels per frame from an external ADC over an SPI host link of at least 1 MHz. | MVP-scaled: reference integrates the ADC [S6]; the pilot die has no front end or ADC (RISK-008); serves MR-002. | PR-025 | requirements-engineer | Should | SPI clock >= 1 MHz [A12]; 64 pixels read per frame | Simulation | Draft |
| REQ-IF-006 | [Pilot] Pilot flash link | The pilot tile shall read the calibration coefficients from an external SPI flash on a second chip select. | Coefficients are not stored on the pilot die; serves MR-003. | PR-005 | requirements-engineer | Should | SPI clock >= 1 MHz [A12]; 128 coefficients read per frame [S2] | Simulation | Draft |
| REQ-IF-007 | [Pilot] Pilot pin budget | The pilot tile shall use no more than 8 dedicated inputs, 8 dedicated outputs and 8 bidirectional pins. | The Tiny Tapeout digital tile provides these pins plus clock and reset [S7]; serves MR-005. | PR-026 | requirements-engineer | Should | Pins used <= 8 inputs, 8 outputs, 8 bidirectional [S7] | Inspection | Draft |
| REQ-IF-008 | [Prod] Pixel channels | The production device shall read 64 pixel channels and 1 die-temperature channel from the partner thermopile die. | Ambient compensation needs the die temperature [S2]; serves MR-003, MR-014. | PR-006 | requirements-engineer | Must | Channels = 64 pixels + 1 temperature [S2] | Inspection | Draft |
| REQ-IF-009 | [Prod] I2C address options | The production device shall offer at least 2 selectable I2C target addresses. | Two sensors on one bus, as with the reference part; serves MR-005. | PR-009 | requirements-engineer | Should | Selectable addresses >= 2 [A13] | Test | Draft |
| REQ-IF-010 | [Prod] Die pixel and gain table | The production device shall load a pixel and gain table that adapts to at least 2 thermopile die types. | Keeps a second die source possible; serves MR-012. | PR-018 | requirements-engineer | Could | Die types supported >= 2 [A14] | Demonstration | Draft |

### SW: software

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-SW-001 | [Both] Host driver and example | The device shall be accompanied by a host driver and an example program for its register map. | Existing 8x8 sensors ship open drivers; serves MR-016. | PR-022 | product-manager | Should | pass: the example builds in a clean checkout and reads frame, count and alarm from a reference host | Demonstration | Draft |
| REQ-SW-002 | [Both] Golden model release | The device shall be accompanied by a released Python golden model of the calibration, presence and count pipeline. | The pilot proof and the published rates use it (WL-14); serves MR-015. | PR-021, PR-024 | product-manager | Should | pass: the model reproduces the RTL output on the 1000 frames of WL-14 [S2] | Inspection | Draft |
| REQ-SW-003 | [Both] Test set release | The device shall be accompanied by the recorded test set of REQ-PERF-015 under an open licence. | A third party can check the published rates; serves MR-015. | PR-021 | product-manager | Should | Third-party rates within 1 percentage point of the published rates [A15] | Demonstration | Draft |

### SEC: security

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-SEC-001 | [Both] Result-only mode | The device shall return zero for every frame register read while result-only mode is set. | The installation is not a camera; serves MR-007. | PR-012 | chief-architect | Should | pass: with the mode set, 128 frame bytes read zero and presence, count and alarm stay readable [S2] | Simulation | Draft |
| REQ-SEC-002 | [Prod] Mode kept through sleep | The production device shall keep result-only mode set through the sleep state and wake. | A wake must not expose a frame; serves MR-007. | PR-012 | chief-architect | Should | pass: the mode bit is set after 100 sleep and wake cycles [A16] | Test | Draft |

### PKG: package

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-PKG-001 | [Prod] Module outline | The production module shall fit within an outline of 11.6 x 8.0 x 4.3 mm. | Matches the footprint of the 8x8 reference part for a drop-in swap; its datasheet draws heights of 4.3 mm and 5.3 mm, so the height match is still to be confirmed (RISK-017) [S5]; serves MR-005. | PR-009 | requirements-engineer | Should | Outline <= 11.6 x 8.0 x 4.3 mm [S5] | Inspection | Draft |
| REQ-PKG-002 | [Prod] Field-of-view variants | The production module shall be offered in at least 2 field-of-view variants, one at or below 36° and one at or above 60°. | Ceiling and wall mounting need wide and narrow views; the reference part offers about 35.6°, 60° and 90° [S6]; serves MR-011. | PR-017 | requirements-engineer | Should | Variants >= 2 with angles <= 36° and >= 60° [A17] | Inspection | Draft |
| REQ-PKG-003 | [Prod] Module unit cost | The production module shall have a unit cost of at most USD 7 at year-3 volume. | A USD 12 ASP leaves a USD 5 margin and sits below USD 18.43 and USD 28.40 for the references [S4][S5]; serves MR-006. | PR-011 | chief-architect | Must | Quoted unit cost <= USD 7 [S4] | Analysis | Draft |

### REL: reliability

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-REL-001 | [Prod] Operating ambient range | The production device shall meet its accuracy and alarm requirements over an ambient range of -20 to 85 °C. | Ceiling nodes and appliance cabinets run warm; serves MR-004. | PR-007 | requirements-engineer | Should | All of REQ-PERF-008 and REQ-PERF-010 pass at -20 °C and 85 °C [A18] | Test | Draft |
| REQ-REL-002 | [Prod] Reliability qualification | The production device shall pass the JEDEC reliability qualification (HTOL, ESD, MSL) of the production plan. | The false-alarm target needs a part that does not drift; the plan carries the line [S3]; serves MR-004. | PR-008 | requirements-engineer | Should | pass: HTOL, ESD and MSL reports show zero failures [S3] | Test | Draft |

### DBG: debug

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-DBG-001 | [Both] Raw-frame injection | The device shall accept a raw 8x8 frame written over I2C in place of the ADC input. | Lets the golden-model frames drive the pilot silicon (WL-14); serves MR-001, MR-002, MR-003. | PR-024 | requirements-engineer | Must | pass: 1000 injected frames reproduce the golden outputs [S2] | Test | Draft |
| REQ-DBG-002 | [Both] Status register | The device shall expose a frame counter and error flags in a status register. | Bring-up needs to see that frames flow; serves MR-005. | PR-025 | requirements-engineer | Should | pass: the counter increments by 1 per processed frame [S2] | Test | Draft |
| REQ-DBG-003 | [Prod] Production test access | The production device shall provide one TEST pad and one analog test-bus pad, with scan-in, scan-out and scan clock on the ADDR, INT and SCL pads while TEST is high. | Production test and front-end and reference trim need access without extra functional pins (ADR-0002); serves MR-003, MR-014. | PR-006 | requirements-engineer | Should | Test pads = 2 (1 TEST, 1 analog bus); scan signals on 3 functional pads [S8] | Inspection | Draft |

### CLK: clocks

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-CLK-001 | [Pilot] Pilot clock | The pilot tile shall run from a 10 MHz clock supplied by the Tiny Tapeout demo board. | Pilot clock of WL-15; serves MR-002. | PR-025 | requirements-engineer | Should | Frames processed >= 10 frames/s at 10 MHz [S2] | Test | Draft |
| REQ-CLK-002 | [Prod] On-chip oscillator | The production device shall derive its frame timing from an on-chip oscillator with no external crystal. | Keeps module cost and size down; serves MR-006. | PR-004 | requirements-engineer | Should | Frame period within ±5% of 100 ms [A19] | Test | Draft |
| REQ-CLK-003 | [Prod] Wake timer range | The production device shall provide a wake timer programmable from 0.1 s to 60 s. | Duty-cycled nodes set their own sampling interval; serves MR-008. | PR-014 | requirements-engineer | Should | Interval range 0.1 s to 60 s [A20] | Test | Draft |

### PROC: process and flow

| ID | Title | Requirement | Rationale | Source | Owner | Priority | Acceptance criterion | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-PROC-001 | [Pilot] Pilot PDK and shuttle | The pilot tile shall be built on the Sky130 PDK for Tiny Tapeout TTSKY27a with GDS ready by 2027-04-30. | The owner's chosen pilot route [S3]; serves MR-006. | PR-026 | cad-engineer | Should | pass: GDS submitted on or before 2027-04-30 [S3] | Inspection | Draft |
| REQ-PROC-002 | [Pilot] Open-flow checks | The pilot tile shall pass design-rule and layout-versus-schematic checks in the open flow. | The shuttle rejects violating layouts; serves MR-006. | PR-026 | cad-engineer | Should | DRC and LVS violations = 0 | Analysis | Draft |
| REQ-PROC-003 | [Pilot] Carrier board | The pilot test setup shall provide a carrier board with a thermopile array, ADC and SPI flash. | The pilot die has none of them (RISK-008, RISK-010); serves MR-002. | PR-025 | cad-engineer | Should | pass: the board delivers live frames to the pilot tile at 10 frames/s [S2] | Demonstration | Draft |
| REQ-PROC-004 | [Both] Open RTL licence | The device RTL and golden model shall be released under the Apache-2.0 licence. | The openness differentiator; templates are Apache-2.0 by default [S6]; serves MR-015, MR-016. | PR-021 | cad-engineer | Should | pass: every released file carries the Apache-2.0 header | Inspection | Draft |
| REQ-PROC-005 | [Prod] Production node | The production device shall be built on a commercial mixed-signal node with an on-chip front end and ADC. | Sky130 cannot hold the front end; a 180 nm-class mixed-signal node with OTP, with the GF180MCU as reference node for estimates, is recorded in ADR-0003 [S3]; serves MR-006. | PR-006 | chief-architect | Should | pass: an ADR records the node and the front-end block list | Inspection | Draft |

## 5. Sizing behind the derived rows

- Pilot frame budget (REQ-PERF-005): one frame period at 10 frames/s is 0.1 s, so a 10 MHz clock gives 1,000,000 cycles per frame [S2]; the cap of 100000 cycles is 10% of it [A1].
- Duty-cycled average (REQ-PWR-005): at 1 frame/s the device is active for 0.1 s of each second at 5 mW and with a 5 ms wake at 5 mW and asleep for 0.895 s at 20 µW, so 0.1 x 5 mW + 0.005 x 5 mW + 0.895 x 0.02 mW = 0.5429 mW [S2][S8]; this equals the budget's 542.9 µW and sits under the 0.6 mW cap (550 µW after margin). Without the wake phase the sum is 0.518 mW.
- Working storage (REQ-MEM-004): 768 + 768 + 768 bits for frame, background and history frame = 2304 bits [S2][A8], plus about 300 configuration bits = 2604 bits, inside 4096 bits.
- Calibration store (REQ-MEM-005): 64 x 2 x 16 bits = 2048 bits [S2] plus 512 bits for ambient and ADC coefficients [A9] = 2560 bits.
- Retained state (REQ-MEM-006): 768 bits of background plus about 300 configuration bits = 1068 bits [A10], rounded up to 1100.
- Overheat history and the 2048-bit pilot cap (closed): the pilot rate-of-rise detector uses a 16-entry frame-maximum history of 192 bits, so pixel state is 768 + 768 + 192 + 66 = 1794 bits inside 2048 [S8]; the per-pixel 768-bit history frame stays in production (REQ-MEM-004) [S8]. Configuration and status registers have their own cap in REQ-MEM-007.

## 6. Change control

After the spec-freeze gate, `docs/product-research/**` is frozen. A change needs an ECO the user approves; changed rows go to `Proposed`, IDs are never reused and withdrawn rows move to the withdrawn-requirements section.

## 7. Withdrawn requirements

None.

## Sources

- [S1] `docs/product-research/requirements/prd.md` (LIR-PR-PRD), 2026-12-15: PR-001 to PR-026.
- [S2] `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), read 2026-12-15: WL-01 to WL-16 targets and its assumptions A1 to A16.
- [S3] `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL), read 2026-12-15: TTSKY27a, earlier 3x2 estimate of 0.056 mm2 cell area (superseded for the block shape by [S8]), GDS-ready date 2027-04-30, production node estimate 180 nm-class, JEDEC qualification line; from Tiny Tapeout tile sizes https://github.com/TinyTapeout/tt-support-tools/blob/main/tech/sky130A/tile_sizes.yaml.
- [S4] `docs/product-research/concept/business-case.md` (LIR-PR-BUSINESS-CASE), read 2026-12-15: ASP USD 12, unit cost USD 7, margin USD 5.
- [S5] `docs/product-research/competition/competitors.md` and `benchmarks.md` (LIR-PR-COMPETITORS, LIR-PR-BENCHMARKS), read 2026-12-15: Grid-EYE AMG8833 11.6 x 8 mm outline with heights 4.3 mm and 5.3 mm both drawn, 3.3 V, typical accuracy ±2.5 °C with no stated conditions (BM-02), NETD 0.16 K typ at 10 frames/s (BM-22), MLX90642 NETD 0.179 K restated (BM-10), Melexis pixel accuracy ±1.5 °C (BM-28, BM-29), ECO-001 revision, USD 18.43 at 1000 (BM-04), MLX90640 USD 28.40 at 100 (BM-09); from Panasonic https://industry.panasonic.eu/products/components/sensors/ir-thermophile-array-sensor-grid-eye.
- [S6] `docs/product-research/concept/mrd.md` (LIR-PR-MRD), read 2026-12-15: MVP scope against Grid-EYE (integrated ADC, fields of view about 35.6°, 60° and 90°), Apache-2.0 templates.
- [S8] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET) and ADR-0001, ADR-0003, ADR-0004, read 2026-12-15: 8x2 block of 16 tiles in 1 slot, 0.1867 mm2 usable at 60% (0.0647 mm2 estimated), die cap 16 mm2 (4 x 4 mm; estimate 5.0 mm2), pixel state 1794 of 2048 bits, register cap 320 bits with 216 allocated; from Tiny Tapeout tile sizes https://github.com/TinyTapeout/tt-support-tools/blob/main/tech/sky130A/tile_sizes.yaml.
- [S7] Tiny Tapeout GPIO specification https://tinytapeout.com/specs/gpio, read 2026-12-15: 8 dedicated inputs, 8 dedicated outputs, 8 bidirectional pins, clock and reset; sky130 pad limits 33 MHz output and 66 MHz input.

## Assumptions

- [A1] Cycle cap of 100000 per frame: one tenth of the 1,000,000 cycles available [S2]. Requirements-engineer; chief architect to confirm. Confirmed by the chief architect in LIR-PR-PPA-BUDGET [S8].
- [A2] 20 frames/s for the fast option, twice WL-04 [S2]. Requirements-engineer; product manager to confirm (competitor 8x8 reports faster, Low confidence).
- [A3] Wake-to-ready within 5 ms, equal to the host readout budget of WL-12 [S2]. Requirements-engineer; chief architect to confirm. Confirmed by the chief architect in LIR-PR-PPA-BUDGET [S8].
- [A4] Duty-cycled average cap of 0.6 mW at 1 frame/s: 0.518 mW without the 5 ms wake phase, 0.5429 mW with it (budget figure 542.9 µW), under the 0.6 mW cap. Requirements-engineer; confirm in `power-states.md`. Confirmed by the chief architect in LIR-PR-PPA-BUDGET [S8].
- [A5] Supply tolerance ±10% (2.97 V to 3.63 V), the customary 3.3 V tolerance. Requirements-engineer.
- [A6] Pilot core power cap of 1 mW at 1.8 V and 10 MHz for about 5000 gates and 1850 flip-flops [S3]; estimate, not a measurement. Chief architect to confirm in the budget. Confirmed by the chief architect in LIR-PR-PPA-BUDGET [S8].
- [A7] Replaced: the production die cap is 16 mm2 (4 x 4 mm; estimate 5.0 mm2), the user's choice of 2026-12-15 recorded in LIR-PR-PPA-BUDGET and ADR-0003 [S8]; the earlier 4 mm2 guess no longer applies.
- [A8] A history frame of 64 x 12 bits = 768 bits for the rate-of-rise detector of WL-07 [S2]. Requirements-engineer.
- [A9] 512 bits for ambient and ADC calibration coefficients on top of 2048 bits. Requirements-engineer; chief architect to confirm. Confirmed by the chief architect in LIR-PR-PPA-BUDGET [S8].
- [A10] About 300 configuration bits, from the pilot estimate of control and configuration flip-flops [S3]. Confirmed by the chief architect in LIR-PR-PPA-BUDGET [S8].
- [A11] Up to 4 count zones; see `LIR-PR-PRD` assumption A1.
- [A12] SPI clock of at least 1 MHz: 64 pixels of 16 bits is 1024 bits per frame, about 10 kbit/s at 10 frames/s [S2]; 1 MHz is 100 times that.
- [A13] 2 selectable I2C addresses, as the reference part offers; requirements-engineer; confirm in interface-spec.
- [A14] 2 die types is the minimum that shows the claim of MR-012 [S6], unconfirmed because no raw-output die source exists.
- [A15] 1 percentage point reproduction tolerance; see `LIR-PR-PRD` assumption A4.
- [A16] 100 sleep and wake cycles as the test count. Requirements-engineer.
- [A17] 36° and 60° taken from the reference part's 35.6° and 60° variants [S6]. Product manager to confirm angles.
- [A18] Ambient range of -20 to 85 °C, the customary industrial range; requirements-engineer; product manager to confirm with appliance OEMs. Confirmed by the chief architect in LIR-PR-PPA-BUDGET [S8].
- [A19] Frame period tolerance of ±5% around 100 ms (10 frames/s [S2]). Requirements-engineer.
- [A20] Wake timer range of 0.1 s to 60 s for building nodes. Requirements-engineer; product manager to confirm.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | requirements-engineer | First draft: requirements for pilot and production derived from PR-001 to PR-026 |
| 0.2 | 2026-12-15 | requirements-engineer | Tiny Tapeout GPIO page re-read, pin counts confirmed. Applied the chief architect's budget changes (ADR-0001, ADR-0003, ADR-0004): pilot block 4x2 of 8 tiles, area caps 0.0925 mm2 and 6 mm2, REQ-MEM-001 narrowed to pixel state, REQ-MEM-007 added, REQ-NUM-003 calibrated pixel, state-storage question closed, assumptions confirmed |
| 0.3 | 2026-12-15 | requirements-engineer | User decisions applied (ADR-0001, ADR-0003 Accepted): pilot 8x2 block of 16 tiles, cell area cap 0.1867 mm2, die cap 16 mm2 (4 x 4 mm); REQ-DBG-003 production test access added |
| 0.4 | 2026-12-15 | requirements-engineer | Review fixes: REQ-PROC-002 verification set to Analysis; duty-cycle sizing aligned to the budget figure of 542.9 µW |
| 1.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
| 1.1 | 2026-12-15 | chief-architect | ECO-001 (ADR-0006): "parity" wording removed from section 3 and the REQ-PERF-008 rationale (reference accuracy is typical, not a limit); REQ-PERF-009 rationale notes that competitor NETD is lower; REQ-PKG-001 rationale flags the 4.3 or 5.3 mm reference height; [S5] refreshed. No statement, value or acceptance criterion changed |
