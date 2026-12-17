# Product requirements document: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-PRD | 1.1 | Draft | 2026-12-15 | requirements-engineer |

**Product:** LIR, an 8x8 thermopile-array sensor SoC (kind SoC, not an NPU) for smart-building occupancy and people count (IDEA-01), with an overheat alarm on the same pipeline (IDEA-02)
**Accountable:** chief-architect
**Inputs:** `docs/product-research/concept/mrd.md` (LIR-PR-MRD), `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL), `docs/product-research/concept/business-case.md` (LIR-PR-BUSINESS-CASE), `docs/product-research/competition/competitive-brief.md`, `docs/product-research/competition/scorecard.md`, `docs/product-research/competition/benchmarks.md`

## 1. Product overview and scope

**Problem.** Today's 8x8 thermal sensors output raw temperatures only, so every host runs its own presence and counting firmware; only a finished node, COMP-milesight-vs351 (PIR presence plus a thermopile, counts over LoRaWAN), counts people on the device, with detection rates of up to 95% for multiple people and up to 99% for one person (BM-13, BM-31) [S5]. Building and appliance OEMs want the answer (occupied, how many, overheated) over the same plain I2C link they already use (LIR-PR-MRD vision, MR-001, MR-002, MR-004, MR-005).

**Product.** LIR is a thermal sensor SoC that reads an 8x8 thermopile array, calibrates it per pixel and reports presence, people count, hot-spot alarm and an optional calibrated frame over I2C with an interrupt pin. The production product is a two-die module (partner thermopile die plus the LIR SoC) sold to HVAC, building-automation and appliance OEMs at a USD 12 ASP target [S4]. The pilot is a digital-only die on the Sky130 open PDK through Tiny Tapeout TTSKY27a [S3]: readout control, calibration, presence and count, and the I2C target, with the thermopile array, analog front end, ADC and calibration flash off-chip on a carrier board (RISK-008).

**MVP scale.** The MRD declares the first product scaled down from Panasonic Grid-EYE as market reference [S1]: the pilot removes the front end and ADC and relaxes accuracy to ±3 °C (WL-05); production holds a ±2.5 °C limit (WL-16), equal to the reference part's typical value and so not a parity claim, and a noise floor of 0.25 K (WL-06), which the reference part and MLX90642 already beat (BM-22, BM-10) [S1][S2][S5]. Rows scaled for the pilot say so in the SRS (`LIR-PR-SRS`, section 3).

**Scope.**

| Scope | In | Out |
| --- | --- | --- |
| Production (deferred commercial track, RISK-001) | Two-die module: partner thermopile die plus LIR SoC with on-chip front end and ADC; I2C target and interrupt; on-sensor presence, count, hot-spot alarm and calibrated frame; result-only mode; host driver and example code | Resolutions above 8x8; imaging-grade thermal cameras; fever and other medical use; automotive cabin sensing [S1] |
| Pilot (open shuttle, Sky130 via Tiny Tapeout TTSKY27a, 8x2 tile block of 16 tiles in 1 slot [S6]) | Digital die: readout control, calibration, presence and count, alarm, I2C target; SPI links to an external ADC and calibration flash; bit-exact check against the Python golden model | Thermopile array, front end, ADC and flash on the die (RISK-008); production NETD, power and accuracy |

## 2. Users and use cases

| Use case | Actor | Workload | Trigger | Successful outcome |
| --- | --- | --- | --- | --- |
| UC-1 Switch ventilation and lighting by real occupancy | HVAC controller (host) at a building-automation OEM | WL-01, WL-02 | Person enters or stays seated in view at 3 m [S2] | Presence flag and interrupt set within 1 s [S2]; room not switched off while occupied |
| UC-2 Count people per meeting room or desk zone | Space-planning system via the host | WL-03, WL-04 | Host polls the count register | Exact count for 0 to 5 people at 2.5 to 3 m ceiling mount [S2] |
| UC-3 Read a calibrated frame for commissioning | Installer or OEM engineer | WL-05, WL-16, WL-12 | Host reads the frame registers | 64 calibrated pixels in 0.25 °C steps [S2] in at most 5 ms at 400 kHz [S2] |
| UC-4 Raise an overheat alarm on an appliance or cabinet | Appliance controller | WL-07, WL-08 | Object crosses the alarm threshold or the rate-of-rise limit | Alarm and hottest-pixel index within 1 s [S2], few false alarms |
| UC-5 Run a ceiling node on a small battery | Battery-powered node firmware | WL-10, WL-11 | Wake timer or host I2C access | Low average power and sleep power with state kept [S2] |
| UC-6 Prove the pipeline on pilot silicon | Verification engineer | WL-14, WL-15 | Replay of recorded frames, then live frames from the external ADC | Bit-exact output and 10 frames/s on Tiny Tapeout silicon [S2] |
| UC-7 Touchless swipe on an appliance | Appliance user | WL-09 | Hand passes at 0.1 to 0.3 m [S2] | Left or right direction reported |

Every Must MR appears in a use case: MR-001 UC-1, MR-002 UC-2, MR-003 and MR-014 UC-3, MR-004 UC-4, MR-005 UC-1 to UC-4, MR-006 by the module cost (PR-011).

## 3. Non-goals

- Fever screening and other medical use: the accuracy of ±3 °C [S2] is far from what body-temperature screening needs (IDEA-06 dropped) [S1].
- Resolutions above 8x8, imaging-grade cameras and any monolithic MEMS-plus-readout die (IDEA-05 dropped) [S1].
- Automotive cabin sensing and functional safety (automotive off): no ASIL, SPFM, LFM or AEC-Q100 grade is required [S1].
- Production NETD, power and accuracy claimed from the pilot die: it has no front end or ADC (RISK-008) [S1].
- On-chip SRAM macros in the pilot and a production-class package for the pilot: pilot chips are engineering samples on a dev kit and carrier board [S3].
- Training or any machine-learning model: the pipeline is fixed-point thresholding and labelling [S2].
- Die-agnostic supply as a differentiator: no raw-output die source was found (MR-012 stays Could and unconfirmed) [S1].

## 4. Product requirements

| ID | Requirement | Source | Priority | Acceptance criterion |
| --- | --- | --- | --- | --- |
| PR-001 | The product shall set the presence flag for one still seated person at 3 m in an office at 20 to 26 °C ambient on WL-01 [S2]. | MR-001 | Must | Detection rate >= 95% on the recorded test set of PR-021 [S2] |
| PR-002 | The product shall raise the presence flag within 1 s of a person entering the field of view on WL-02 [S2]. | MR-001 | Must | Latency from entry to flag or interrupt change <= 1 s [S2] |
| PR-003 | The product shall report the exact number of people for 0 to 5 people at ceiling mount 2.5 to 3 m on WL-03 [S2]. | MR-002 | Must | Exact-count rate >= 90% on the recorded test set of PR-021 [S2] |
| PR-004 | The product shall run the full calibration, presence and count pipeline at 10 frames/s without dropping a frame on WL-04 [S2]. | MR-002 | Must | Frames processed on-chip >= 10 frames/s [S2] |
| PR-005 | A pilot tile shall output a calibrated 8x8 frame in 0.25 °C steps over 0 to 100 °C on WL-05 [S2]. | MR-003 | Must | Absolute accuracy within ±3 °C against a reference blackbody [S2] |
| PR-006 | The production product shall output a calibrated 8x8 frame over 0 to 80 °C on WL-16, within a limit equal to the typical accuracy of the 8x8 reference part [S2][S5]. | MR-003, MR-014 | Must | Absolute accuracy within ±2.5 °C against a reference blackbody [S2] |
| PR-007 | The product shall raise the overheat alarm and the hottest-pixel index within 1 s of an object crossing the threshold on WL-07 [S2]. | MR-004 | Must | Latency from threshold crossing to alarm <= 1 s [S2] |
| PR-008 | The product shall raise no false overheat alarm in normal appliance operation on WL-08 [S2]. | MR-004 | Must | False alarms <= 1 per 1000 h over the recorded appliance cycles [S2] |
| PR-009 | The product shall present an I2C target with an interrupt pin through which a host reads frames and results on WL-12 [S2]. | MR-005 | Must | pass: a host driver reads the frame, the count and the flags over I2C and receives the interrupt on a presence, count or alarm event |
| PR-010 | The product shall let a host read the 128-byte frame and 4 result bytes at 400 kHz I2C on WL-12 [S2]. | MR-005 | Must | Readout time of 132 bytes <= 5 ms [S2] |
| PR-011 | The production module shall have a unit cost low enough to sell at the USD 12 ASP target with a USD 5 margin, below the distributor prices of USD 18.43 and USD 28.40 for the 8x8 and 32x24 references [S4][S5]. | MR-006 | Must | Quoted unit cost <= USD 7 per module at year-3 volume [S4] |
| PR-012 | The production product shall keep the thermal frame inside the part unless the host enables frame readout, so that an installation is not a camera [S1]. | MR-007 | Should | pass: with result-only mode set, every frame register read returns zero and presence, count and alarm results stay readable |
| PR-013 | The production product shall run the full pipeline at 10 frames/s on WL-10 from a 3.3 V supply [S2]. | MR-008 | Should | Average SoC power <= 5 mW with the sensor die excluded [S2] |
| PR-014 | The production product shall hold its configuration and background frame in a sleep state on WL-11 [S2]. | MR-008 | Should | Sleep power <= 20 µW with state kept [S2] |
| PR-015 | The production product shall keep the noise floor low enough for a seated person at room scale on WL-06 [S2]. | MR-009 | Should | NETD <= 0.25 K at 10 frames/s [S2] |
| PR-016 | The product shall let a host set the presence threshold, count zones and two alarm thresholds over I2C without new firmware in the sensor [S2]. | MR-010 | Should | pass: a host changes each setting by register write and the next frame uses the new value, with up to 4 zones [A1] |
| PR-017 | The production module shall be offered in a wide and a narrow field-of-view variant for ceiling and wall mounting [S1]. | MR-011 | Should | At least 2 field-of-view variants with a datasheet angle each [A2] |
| PR-018 | The production product shall accept a second thermopile die type through a configurable pixel and gain table [A3]. | MR-012 | Could | pass: calibration of a second die type completes without a silicon change; not claimed externally until a die source is confirmed |
| PR-019 | The product shall report a left or right swipe of a hand at 0.1 to 0.3 m on WL-09 [S2]. | MR-013 | Could | Direction accuracy >= 90% [S2] |
| PR-020 | The product shall be verified on a recorded 8x8 frame set that covers empty rooms, 1 to 5 people and a hot object [S2]. | MR-015 | Should | Test set of >= 1000 raw frames published with the measured presence and count rates [S2] |
| PR-021 | The product shall be accompanied by an open, licensed test set and golden model used to measure the rates in PR-001 and PR-003 [S2]. | MR-015 | Should | pass: a third party reproduces the published detection and exact-count rates from the released files within 1 percentage point [A4] |
| PR-022 | The product shall ship with a host driver and example code for the I2C register map [S1]. | MR-016 | Should | pass: the example builds and reads a frame, the count and the alarm from a reference host in a clean checkout |
| PR-023 | The production product shall offer a faster frame-readout option for fast-moving scenes on WL-04 [S2]. | MR-017 | Could | Frames processed on-chip >= 20 frames/s in the option [A5] |
| PR-024 | A pilot tile shall reproduce the calibrated frames, flags and counts of the Python golden model on WL-14 [S2]. | MR-001, MR-002, MR-003 | Must | Bit-exact agreement on 100% of 1000 recorded frames [S2] |
| PR-025 | A pilot tile shall process frames from the external ADC over SPI at a 10 MHz clock on WL-15 [S2]. | MR-002 | Should | Frames processed >= 10 frames/s at 10 MHz [S2] |
| PR-026 | A pilot tile shall fit the Tiny Tapeout block estimated for it with no SRAM macro and with its state in registers on WL-13 [S2][S3]. | MR-006 | Should | Pixel-state storage <= 2048 bits [S2] and cell area <= 0.1867 mm2 usable in an 8x2 block of 16 tiles [S6] |

## 5. Release criteria

| Target | Gate | Evidence that the PRD is met |
| --- | --- | --- |
| Pilot design complete | G8 | RTL passes the golden-model comparison of PR-024 in simulation; design fits the 8x2 block of PR-026 |
| Pilot tapeout | G10 | GDS submitted before the May 2027 TTSKY27a deadline [S3]; DRC and LVS clean in the open flow |
| Pilot validated silicon | G11 | PR-024 and PR-025 measured on chips on the dev kit and carrier board; PR-009, PR-010 and PR-016 pass with the host driver of PR-022 |
| Production readiness (deferred) | G12 | PR-001 to PR-008, PR-011, PR-013 to PR-015 measured on the production module; PR-020 and PR-021 test set published |

Gate numbers follow the stage plan in the plugin's gate list; the program manager owns the gate dates.

## 6. Requirement quality review

- Singular: every row has one `shall`; PR-009 and PR-010 split the interface from its readout time, PR-020 and PR-021 split the test set from its release.
- Verifiable: every acceptance criterion holds a number with a comparison or a `pass` condition with what passes.
- State not how: no array size, dataflow or vendor is named; the I2C, SPI and Tiny Tapeout names are market or shuttle constraints (MR-005, RISK-008).
- Priority: 12 Must rows, 11 Should rows and 3 Could rows [A6]; every row inherits the priority of its highest MR or is lower, never higher.
- Feasibility: WL-06, WL-10, WL-11 and WL-16 depend on the production front end and are not provable on the pilot (RISK-001, RISK-008).

## 7. Open issues

| Issue | Owner | Due gate | Risk |
| --- | --- | --- | --- |
| Test set of 1000 frames is recorded in S3 and S4 and needs a carrier board with a sensor source | product-manager | G8 | RISK-010 |
| Count zones (4) and fast-readout rate (20 frames/s) are requirements-engineer assumptions | product-manager | G3 | RISK-003 |
| Pilot fits the 8x2 block: estimate 0.0647 mm2 against 0.1867 mm2 usable [S6] | chief-architect | G8 | RISK-007 |
| Unit cost of USD 7 is an estimate, not a quote | product-manager | G3 | RISK-015 |
| Privacy mode claim needs a second datasheet search | product-manager | G3 | RISK-016 |

All MRs from MR-001 to MR-017 [S1] are covered by a PR; no Must MR is left to an SRS row alone.

## Sources

- [S1] `docs/product-research/concept/mrd.md` (LIR-PR-MRD), read 2026-12-15: MR-001 to MR-017, MVP scope against Panasonic Grid-EYE, out-of-scope list, differentiators.
- [S2] `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), read 2026-12-15: WL-01 to WL-16 metrics and targets (its assumptions A1 to A16 set by the product manager in S1 and S2).
- [S3] `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL), read 2026-12-15: TTSKY27a, earlier 3x2 estimate (superseded for the block shape by [S6]), May 2027 deadline; from Tiny Tapeout `tile_sizes.yaml` https://github.com/TinyTapeout/tt-support-tools/blob/main/tech/sky130A/tile_sizes.yaml.
- [S4] `docs/product-research/concept/business-case.md` (LIR-PR-BUSINESS-CASE), read 2026-12-15: ASP USD 12, unit cost USD 7, margin USD 5 per module.
- [S5] `docs/product-research/competition/benchmarks.md` (LIR-PR-BENCHMARKS), read 2026-12-15: BM-02 accuracy ±2.5 °C for COMP-panasonic-grid-eye-amg8833, BM-04 USD 18.43 at 1000, BM-09 USD 28.40 at 100, BM-13 and BM-31 detection rates of up to 95% (multiple people) and up to 99% (single person) for COMP-milesight-vs351 (Low confidence), BM-02 a typical value with no stated conditions, BM-22 Grid-EYE NETD 0.16 K typ at 10 frames/s, BM-10 MLX90642 NETD 0.179 K restated; ECO-001 revision.
- [S6] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET) and ADR-0001, read 2026-12-15: pilot on an 8x2 block of 16 tiles in 1 slot (user choice 2026-12-15), 0.1867 mm2 usable at 60% utilisation, estimate 0.0647 mm2.

## Assumptions

- [A1] Up to 4 count zones: the requirements-engineer's sizing for a meeting room; confirm with the product manager and OEM interviews.
- [A2] At least 2 field-of-view variants: the reference part has three (about 35.6°, 60° and 90° [S1]); the MRD asks for wide and narrow. Product manager to confirm angles.
- [A3] A second die type is a Could row from MR-012, unconfirmed because no raw-output die source exists [S1]; 2 die types is the minimum that proves the claim.
- [A4] 1 percentage point reproduction tolerance for the published rates: requirements-engineer judgement; chief architect to confirm.
- [A5] 20 frames/s for the faster option, twice WL-04 [S2]; competitor 8x8 sensors report faster still (COMP-eps-global-paf9701c1, Low confidence). Product manager to confirm.
- [A6] Row counts by priority are a count of the table in section 4; no external source.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | requirements-engineer | First draft: 26 product requirements covering MR-001 to MR-017, use cases, non-goals and release criteria |
| 0.2 | 2026-12-15 | requirements-engineer | Pilot block changed from 3x2 to 4x2 of 8 tiles (ADR-0001, LIR-PR-PPA-BUDGET); PR-026 area value updated |
| 0.3 | 2026-12-15 | requirements-engineer | Pilot block changed to 8x2 of 16 tiles (user decision, ADR-0001); PR-026 area value and release criteria updated |
| 0.4 | 2026-12-15 | requirements-engineer | Review fixes: open issues given due gates G3 and G8 instead of G2 |
| 1.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
| 1.1 | 2026-12-15 | chief-architect | ECO-001 (ADR-0006): VS351 count figure corrected to the datasheet detection rates (BM-13, BM-31); "parity" wording removed from the MVP note and PR-006 (reference accuracy is typical, not a limit); noise note added; [S5] refreshed. No PR value or acceptance criterion changed |
