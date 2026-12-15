# Use-case catalogue: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-WORKLOAD-CATALOGUE | 1.0 | Approved | 2026-12-15 | product-manager |

**As of:** 2026-12-15 (current); every source is dated on or before it.
**Product kind:** SoC, not an NPU. Following the skill's "Other SoCs" adaptation, this file is a use-case catalogue that keeps the Workload table and its `WL-NN` IDs. Column mapping: Workload is the use case; Model the algorithm or firmware kernel; Params the key data size (pixels, coefficients, thresholds); Precision the word width; Seq in and Seq out the input and output of one evaluation; Batch the number of concurrent sensor streams.

## Scope

- Pursued ideas: IDEA-01 (thermal occupancy and people-count module) and IDEA-02 (overheat and hot-spot monitor on the same SoC). Segments: smart building and HVAC occupancy; appliance and cabinet overheat (`LIR-PR-MARKET-SIZING`).
- Success criteria of the brief, ranked (S3 and S4 trade against this order):
  1. Correct answers at the sensor: presence, people count and hot-spot alarm accuracy (WL-01, WL-03, WL-08), because the differentiating job is the answer, not the frame (IDEA-01).
  2. Fit on the Tiny Tapeout Sky130 pilot tiles with the sensor and ADC off-chip (WL-13, WL-14; RISK-007, RISK-008), because the pilot is the owner's chosen route.
  3. Power for battery-powered building nodes (WL-10, WL-11).
  4. Frame rate and host readout time (WL-04, WL-12).
  A lower-ranked criterion may not add a block that a higher one argues against (for example a larger frame history for a higher frame rate if it breaks the tile fit).
- Classes in: presence detection, people counting, calibrated temperature frame, overheat alarm, power, host interface, on-chip memory footprint, pilot bit-exact pipeline. Gesture (IDEA-07, dropped) is kept as one `Could` row (WL-09) because the same frame pipeline can serve it at no hardware cost.
- Classes out: fever screening (IDEA-06, dropped): medical body-temperature screening needs far tighter accuracy than an 8x8 array with ±3 °C calibration offers [A5]; LLM, speech, translation and vision CNN classes: not part of a thermal sensor SoC.
- Feature pressure: per-pixel calibration stresses multiply-accumulate and coefficient storage (WL-05); presence and counting stress the background-frame store and a connected-component labeller (WL-01, WL-03); the overheat alarm stresses a second threshold path and rate-of-rise history (WL-07); power stresses duty cycling and a low-leakage sleep state (WL-11).
- Targets are `[A#]` use-case assumptions set in S1 from the job each use case serves. S2 checked them against the competitor benchmarks [S2]: only WL-16 (new) takes a competitor figure, as parity, not a lead; the other targets are unchanged.
- Pilot versus production (S2 update): WL-05 is the pilot accuracy (±3 °C, relaxed, set by the external sensor and ADC); WL-16 is the production accuracy, tightened in S2 to the 8x8 reference part so a drop-in swap does not degrade the host (MR-014) [S2]. WL-06 (NETD) keeps 0.25 K in production: it beats the only published 8x8 figure, 0.316 K restated for COMP-heimann-sensor-htpa8x8d, while the 0.145 K of COMP-melexis-mlx90642 is a 32x24 part in another class [S2]. WL-06, WL-16, WL-10 and WL-11 depend on the production front end and ADC; the pilot die has neither (RISK-008) and is judged on WL-12 to WL-15.

## Workloads

| ID | Workload | Model | Params | Precision | Seq in | Seq out | Batch | Metric | Target | Source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| WL-01 | Room presence (HVAC occupancy) | Background subtraction with adaptive background and threshold | 64 pixels, 1 background frame | 16-bit fixed point | 8x8 calibrated frame | 1 presence flag | 1 | Detection rate, one still seated person at 3 m [A1] | >= 95% [A1] | [A1] |
| WL-02 | Room presence (HVAC occupancy) | Background subtraction with adaptive background and threshold | 64 pixels, 1 background frame | 16-bit fixed point | 8x8 calibrated frame | 1 presence flag | 1 | Latency from person entering view to presence flag | <= 1 s [A2] | [A2] |
| WL-03 | People counting (meeting rooms, desks) | Threshold plus connected-component labelling and blob count | 64 pixels, up to 7 blobs | 16-bit fixed point | 8x8 calibrated frame | Count 0 to 7 | 1 | Exact-count rate, 0 to 5 people, ceiling mount 2.5 to 3 m [A3] | >= 90% [A3] | [A3] |
| WL-04 | People counting (meeting rooms, desks) | Full calibration, presence and count pipeline | 64 pixels | 16-bit fixed point | 8x8 raw frame | Count and flags | 1 | Frames processed per second on-chip | >= 10 frames/s [A4] | [A4] |
| WL-05 | Calibrated temperature frame (pilot) | Per-pixel offset and gain, ambient compensation, linearisation | 64 x 2 coefficients plus ambient | 16-bit fixed point | 8x8 raw counts plus ambient reading | 8x8 frame in 0.25 °C steps [A5] | 1 | Absolute object-temperature accuracy over 0 to 100 °C [A5] | within ±3 °C [A5] | [A5] |
| WL-06 | Calibrated temperature frame (production noise) | Front end, ADC and calibration (production) | 64 pixels | 16-bit ADC | 8x8 frame | 8x8 frame | 1 | NETD at 10 frames/s [A6] | <= 0.25 K [A6] | [A6], [S2] |
| WL-07 | Overheat and hot-spot alarm | Absolute threshold plus rate-of-rise detector | 64 pixels, 2 thresholds, 1 history frame | 16-bit fixed point | 8x8 calibrated frame | Alarm flag and hottest-pixel index | 1 | Latency from object crossing threshold to alarm | <= 1 s [A7] | [A7] |
| WL-08 | Overheat and hot-spot alarm | Absolute threshold plus rate-of-rise detector | 64 pixels, 2 thresholds, 1 history frame | 16-bit fixed point | 8x8 calibrated frame | Alarm flag and hottest-pixel index | 1 | False alarms in normal appliance operation | <= 1 per 1000 h [A8] | [A8] |
| WL-09 | Touchless swipe gesture (Could) | Centroid track over a short frame window | 64 pixels, 4 frames | 16-bit fixed point | 4 consecutive 8x8 frames | Left, right or none | 1 | Direction accuracy for a hand at 0.1 to 0.3 m [A9] | >= 90% [A9] | [A9] |
| WL-10 | Continuous sensing power (production) | Front end, ADC, calibration and analytics at 10 frames/s | 64 pixels | 16-bit | 8x8 raw frame | Count and flags | 1 | Average SoC power, sensor die excluded | <= 5 mW [A10] | [A10] |
| WL-11 | Sleep power (production) | Wake timer and I2C wake | n/a | n/a | n/a | n/a | 1 | Sleep power with state kept | <= 20 µW [A11] | [A11] |
| WL-12 | Host readout | I2C target register read of frame and results | 128-byte frame plus 4 result bytes [A12] | 8-bit bus | Host read request | 132 bytes | 1 | Readout time at 400 kHz I2C [A12] | <= 5 ms [A12] | [A12] |
| WL-13 | On-chip memory footprint | Frame and background registers; coefficients streamed from external SPI flash | 64 x 12-bit frame plus 64 x 12-bit background [A13] | 12-bit | n/a | n/a | 1 | On-chip state storage | <= 2048 bits [A13] | [A13] |
| WL-14 | Pilot: bit-exact pipeline | Calibration, presence and count pipeline against the Python golden model | 64 pixels, 64 x 2 coefficients | 16-bit fixed point | 1000 recorded raw 8x8 frames [A14] | Calibrated frames, flags and counts | 1 | Bit-exact agreement with the golden model | 100% of frames [A14] | [A14] |
| WL-15 | Pilot: throughput on Tiny Tapeout silicon | Calibration, presence and count pipeline | 64 pixels | 16-bit fixed point | 8x8 raw frame over SPI from an external ADC | Results over I2C | 1 | Frames processed per second at a 10 MHz pilot clock [A15] | >= 10 frames/s [A15] | [A15] |
| WL-16 | Calibrated temperature frame (production accuracy) | Front end, ADC, per-pixel calibration and ambient compensation (production) | 64 x 2 coefficients plus ambient | 16-bit fixed point | 8x8 raw counts plus ambient reading | 8x8 frame in 0.25 °C steps [A5] | 1 | Absolute object-temperature accuracy over 0 to 80 °C [A16] | within ±2.5 °C [A16] | [A16], [S2] |

## Metric definitions

- **Detection rate (WL-01):** share of test sequences with a person present in which the presence flag is set within the WL-02 latency; scenes: one still seated adult at 3 m [A1] in an office at 20 to 26 °C ambient [A1].
- **Latency (WL-02, WL-07):** wall-clock time from the event (a person entering view, an object crossing the alarm threshold) to the flag or interrupt pin changing, at the WL-04 frame rate.
- **Exact-count rate (WL-03):** share of labelled frames in which the reported count equals the ground-truth count; counts 0 to 5 [A3].
- **Accuracy (WL-05):** largest absolute difference between the reported pixel temperature and a reference blackbody over the stated range, after one-time calibration.
- **NETD (WL-06):** standard deviation of a pixel's reading over a uniform blackbody, at the stated frame rate, in kelvin.
- **False alarm rate (WL-08):** alarms raised per hour of normal operation with no fault present, over a recorded test set of appliance cycles.
- **Power (WL-10, WL-11):** average power of the LIR SoC with the thermopile die excluded, at 3.3 V [A10].
- **Bit-exact agreement (WL-14):** every output word of the RTL or silicon equals the golden model's output for the same raw input.

## Benchmark alignment

No public benchmark suite covers thermal-array presence or counting. MLPerf Tiny (tasks at v1.3: image classification on CIFAR-10, person detection on COCO, keyword spotting, anomaly detection, streaming wakeword) has no thermal or infrared task [S1]; its person-detection task uses visible-light images and is not comparable. S2 normalises competitor claims to the rows above (frame rate, accuracy, detection range, power) instead of to a suite.

| Row | Benchmark task | Note |
| --- | --- | --- |
| WL-01 to WL-15 | None [S1] | Use-case rows; test sets are recorded in S3 |

## Pilot workload

The pilot (WL-14, WL-15) runs the calibration, presence and count pipeline bit-exact against a Python golden model on recorded raw frames, then live from an external ADC over SPI. The thermopile array, its front end and the ADC are off-chip on the test board (RISK-008). On-chip state is held in registers within WL-13, and calibration coefficients stream from an external SPI flash each frame, so the design fits Tiny Tapeout tiles without SRAM macros [A13]. The pilot clock of 10 MHz [A15] gives one million cycles per frame at 10 frames/s [A4][A15], far more than the pipeline needs for 64 pixels [A15].

Sanity checks: WL-12 at 400 kHz moves 132 bytes, about 1188 bit-times with the acknowledge bit, in about 3 ms [A12], inside the 5 ms target [A12]. WL-13 holds 1536 bits (64 x 12 x 2) [A13], inside 2048 bits [A13].

## Sources

- [S1] MLCommons, "MLPerf Inference: Tiny" benchmark page, retrieved 2026-12-14: tasks image classification (CIFAR-10), person detection (COCO), keyword spotting (Speech Commands), anomaly detection (ADMOS ToyCar), streaming wakeword; latest version v1.3 for every task; no thermal or infrared task. https://mlcommons.org/benchmarks/inference-tiny/
- [S2] Project file `docs/product-research/competition/benchmarks.md` (LIR-PR-BENCHMARKS), read 2026-12-15: BM-02 COMP-panasonic-grid-eye-amg8833 accuracy ±2.5 °C over 0 to 80 °C (distributor listing, Low); BM-05 COMP-heimann-sensor-htpa8x8d NETD 0.1 K at 1 Hz, restated 0.316 K at 10 frames/s; BM-10 COMP-melexis-mlx90642 NETD 0.065 K at 2 Hz, restated 0.145 K, 32x24.

## Assumptions

- [A1] Presence detection rate of at least 95% for one still seated person at 3 m, office ambient 20 to 26 °C: the level an HVAC controller needs so that it does not switch off an occupied room more than about once a working day. Product-manager judgement; confirm with OEM interviews.
- [A2] Presence latency of at most 1 s: lighting and ventilation should react before a person notices. Judgement.
- [A3] Exact-count rate of at least 90% for 0 to 5 people, ceiling mount 2.5 to 3 m: meeting-room booking and space planning tolerate an occasional miscount. Judgement; confirm with facility managers.
- [A4] At least 10 frames/s processed on-chip: a person walking at about 1.4 m/s crosses an 8x8 field of view at 3 m in a few seconds, so 10 frames/s gives several frames per pixel crossing. Judgement.
- [A5] Absolute accuracy within ±3 °C over 0 to 100 °C, frame output in 0.25 °C steps: enough to separate a person (about 10 °C above room air at the skin surface) from the background and to set an overheat threshold with margin; 100 °C covers cooktop and cabinet hot spots. Not adequate for fever screening. Judgement.
- [A6] NETD of at most 0.25 K at 10 frames/s for the production front end: a seated person filling part of a pixel at 3 m gives a contrast of the order of 1 K, so a 0.25 K noise floor keeps a signal-to-noise ratio of about 4. Judgement, confirm in S3.
- [A7] Overheat alarm latency of at most 1 s: protective switch-off should follow well within the time a hot spot takes to cause damage. Judgement; confirm with appliance OEMs.
- [A8] At most 1 false alarm per 1000 hours: a nuisance alarm more often than about once a year of daily use erodes trust. Judgement.
- [A9] Swipe direction accuracy of at least 90% for a hand at 0.1 to 0.3 m. Judgement; Could row only.
- [A10] Average SoC power of at most 5 mW at 10 frames/s, 3.3 V, sensor die excluded: lets a mains-free building node run on a small battery with duty cycling. Judgement; confirm in S3 from the power-state spec.
- [A11] Sleep power of at most 20 µW with state kept: duty-cycled battery nodes spend most time asleep. Judgement.
- [A12] Host readout of a 128-byte frame (64 pixels x 2 bytes) plus 4 result bytes at 400 kHz I2C (Fast mode) in at most 5 ms; 132 bytes x 9 bit-times = 1188 bit-times = about 3 ms. Arithmetic plus judgement.
- [A13] On-chip state of at most 2048 bits: a 64 x 12-bit current frame plus a 64 x 12-bit background frame is 1536 bits; calibration coefficients are streamed from external SPI flash rather than stored, to fit Tiny Tapeout tiles (RISK-007). Design choice of the product manager; chief architect to confirm in S3.
- [A14] Pilot test set of 1000 recorded raw frames covering empty rooms, 1 to 5 people and a hot object; to be recorded on the test board in S3. Judgement.
- [A15] Pilot clock of 10 MHz on the Tiny Tapeout tile; the pipeline needs of the order of a few thousand cycles per frame for 64 pixels, against one million available at 10 frames/s. Judgement; confirm against the shuttle's clock limits in S3.
- [A16] Production accuracy within ±2.5 °C over 0 to 80 °C: parity with the 8x8 reference part (BM-02 in S2), which LIR replaces in existing hosts (MR-005, MR-014); not a lead. Product-manager decision in S2; chief architect to confirm feasibility of the production front end in S3.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 | product-manager | First draft: use-case catalogue for IDEA-01 and IDEA-02 with pilot rows |
| 0.2 | 2026-12-15 | product-manager | S2 check: WL-05 labelled pilot; WL-16 production accuracy ±2.5 °C added; WL-06 kept at 0.25 K with competitor basis |
| 0.3 | 2026-12-15 | product-manager | As-of date moved to 2026-12-15 (G1 review fix); sources unchanged |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
