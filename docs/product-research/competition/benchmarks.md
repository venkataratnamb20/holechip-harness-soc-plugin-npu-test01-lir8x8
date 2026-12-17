# Benchmarks: LIR 8x8 thermopile infrared array temperature-sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-BENCHMARKS | 2.1 | Draft | 2026-12-15 | competitive-analyst |

Project: lir · Segment: edge (low-resolution thermopile sensing, commercial) · As of: 2026-12-15

## Method

- No public benchmark suite covers thermal-array presence, counting or temperature accuracy: MLPerf Tiny has no thermal or infrared task, and its person-detection task uses visible-light images (`workload-catalogue.md`, its [S1]). So every row is a vendor datasheet value or a distributor claim, normalised to the `WL-` use-case rows, and the Scenario column is `n/a`.
- Each row keeps the raw Result and Unit as the source gives them. Normalized restates the result on the basis of the matching `WL-` row, or is `n/a` when the conditions differ.
- Derived values carry an `[A#]` naming their inputs. NETD is restated from the vendor's frame rate to 10 frames/s by a first-order rule [A3]; the pixel population behind each NETD figure is stated in [A7].
- ECO-001 (2026-12-15): rows BM-01 to BM-03, BM-05 to BM-08, BM-10, BM-11 and BM-13 were corrected from the vendor datasheets read on 2026-12-15 (`docs/research/datasheet-verification-2026-12-15.md`) and BM-22 to BM-31 were added; BM-02, BM-11 and BM-13 changed meaning, so read their text again.
- Confidence: High = vendor datasheet with stated conditions and no scaling; Medium = datasheet value without full conditions, or a datasheet value scaled once; Low = distributor or third-party figure, an estimate, a vendor figure labelled "estimated", an "up to" bound, or a restated value from a third-party-hosted or old copy. Scaling or combining conditions lowers a row one level.
- `OURS` rows are modelled targets from the workload catalogue, not measurements; their Source is the `WL-` or `MR-` row and Confidence is Low until an S4 model or silicon backs them.
- Power: sensor-module figures include the thermopile die; `OURS` power excludes it (WL-10), so power rows are not compared one to one [A2].

## Normalisation basis

| Benchmark | Model | Sequence lengths (in / out) | Precision | Accuracy target | Scenarios and metric | Source |
| --- | --- | --- | --- | --- | --- | --- |
| Presence (this project) | Background subtraction with adaptive threshold | 8x8 calibrated frame / 1 flag | 16-bit fixed point | Detection rate >= 95% at 3 m, still seated person | n/a; detection rate and latency <= 1 s | WL-01, WL-02 |
| People count (this project) | Threshold plus connected-component labelling | 8x8 frame / count 0 to 7 | 16-bit fixed point | Exact count >= 90%, 0 to 5 people, ceiling 2.5 to 3 m | n/a; exact-count rate | WL-03, WL-04 |
| Temperature accuracy (this project) | Per-pixel calibration | 8x8 raw frame / 0.25 °C steps | 16-bit fixed point | Production: within ±2.5 °C over 0 to 80 °C (WL-16); pilot: ±3 °C over 0 to 100 °C (WL-05) | n/a; largest error against a blackbody | WL-16, WL-05 |
| NETD (this project) | Front end, ADC and calibration | 8x8 frame / 8x8 frame | 16-bit ADC | At most 0.25 K at 10 frames/s | n/a; pixel standard deviation on a uniform blackbody | WL-06 |
| Power (this project) | Production SoC, sensor die excluded | n/a | 16-bit | At most 5 mW active at 10 frames/s; 20 µW sleep | n/a; average power at 3.3 V | WL-10, WL-11 |

## Benchmark table

| ID | Product | Benchmark | Model | Precision | Scenario | Result | Unit | Normalized | Normalized unit | Source | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BM-01 | COMP-panasonic-grid-eye-amg8833 | Vendor datasheet: selectable frame rate, 1 or 10 typ (WL-04 basis) | n/a | n/a | n/a | 10 | frames/s | 10 [A1] | frames/s | [S25] | Medium |
| BM-02 | COMP-panasonic-grid-eye-amg8833 | Vendor datasheet: object temperature accuracy, typical value (not a limit), high gain 0 to 80 °C, no conditions stated (WL-05 basis) | n/a | n/a | n/a | 2.5 | degC | n/a | n/a | [S25] | Medium |
| BM-03 | COMP-panasonic-grid-eye-amg8833 | Derived supply power incl. sensor die, 3.3 V x 4.5 mA typ normal mode, frame rate not stated (WL-10 basis) | n/a | n/a | n/a | 15 | mW | n/a | n/a | [S25] [A2] | Low |
| BM-04 | COMP-panasonic-grid-eye-amg8833 | Distributor price at 1000 units, tape and reel (MR-006 basis) | n/a | n/a | n/a | 18.43 | USD | 18.43 [A4] | USD | [S20] | Low |
| BM-05 | COMP-heimann-sensor-htpa8x8d | Vendor overview Rev.03: NETD (estimated) at 1 Hz (WL-06 basis) | n/a | 16-bit ADC | n/a | 0.1 | K | 0.316 [A3] | K | [S4] | Low |
| BM-06 | COMP-heimann-sensor-htpa8x8d | Derived supply power incl. sensor die, 3.3 V x 4 mA (WL-10 basis) | n/a | 16-bit ADC | n/a | 13 | mW | n/a | n/a | [S4] [A2] | Low |
| BM-07 | COMP-melexis-mlx90640 | Vendor datasheet Table 14: NETD average at 1 Hz, BAA 110° FOV, all pixels, To = Ta = 25 °C; headline 0.1 K is the best-case minimum (WL-06 basis) | n/a | n/a | n/a | 0.14 | K | 0.443 [A3] | K | [S9] | Low |
| BM-08 | COMP-melexis-mlx90640 | Derived supply power typ incl. sensor die, 3.3 V x 20 mA typ (max 25 mA = 82.5 mW; feature list says below 23 mA) (WL-10 basis) | n/a | n/a | n/a | 66 | mW | n/a | n/a | [S9] [A2] | Low |
| BM-09 | COMP-melexis-mlx90640 | Distributor price at 100 units (MR-006 basis) | n/a | n/a | n/a | 28.4 | USD | 28.4 [A4] | USD | [S21] | Low |
| BM-10 | COMP-melexis-mlx90642 | Vendor datasheet Table 21: NETD average at 2 Hz, BCA 110° FOV, all pixels, To = 30 °C, Ta = 25 °C; headline 65 mK is the best-case minimum (WL-06 basis) | n/a | n/a | n/a | 0.08 | K | 0.179 [A3] | K | [S26] | Medium |
| BM-11 | COMP-omron-d6t-44l-06 | Vendor brochure: accuracy max at Tx/Ta 25/25, 45/25 and 45/45 °C, 5 V; ±3.0 °C max applies only at Tx 25 °C, Ta 45 °C (WL-05 basis) | n/a | n/a | n/a | 1.5 | degC | n/a | n/a | [S14] | Medium |
| BM-12 | COMP-eps-global-paf9701c1 | Breakout seller: accuracy, -20 to 380 °C range (WL-05 basis) | n/a | n/a | n/a | 1 | degC | n/a | n/a | [S15] | Low |
| BM-13 | COMP-milesight-vs351 | Vendor datasheet: detection rate, multiple people, up to, 40 to 50 cm apart (WL-03 basis) | n/a | n/a | n/a | <=95 | % | n/a | n/a | [S23] | Low |
| BM-14 | OURS | Target: presence detection rate, seated person at 3 m | Background subtraction | 16-bit fixed point | n/a | >=95 | % | n/a | n/a | WL-01, MR-001 | Low |
| BM-15 | OURS | Target: exact people-count rate, 0 to 5 people | Threshold plus labelling | 16-bit fixed point | n/a | >=90 | % | n/a | n/a | WL-03, MR-002 | Low |
| BM-16 | OURS | Target: production absolute temperature accuracy over 0 to 80 °C | Per-pixel calibration | 16-bit fixed point | n/a | 2.5 | degC | n/a | n/a | WL-16, MR-014 | Low |
| BM-17 | OURS | Target: NETD at 10 frames/s, production front end | Front end and ADC | 16-bit ADC | n/a | <=0.25 | K | n/a | n/a | WL-06, MR-009 | Low |
| BM-18 | OURS | Target: frames processed on-chip | Calibration, presence, count | 16-bit fixed point | n/a | >=10 | frames/s | >=10 [A6] | frames/s | WL-04 | Low |
| BM-19 | OURS | Target: average SoC power, sensor die excluded | Production SoC | 16-bit | n/a | <=5 | mW | n/a | n/a | WL-10, MR-008 | Low |
| BM-20 | OURS | Target: sleep power, state kept | Wake timer | n/a | n/a | <=20 | uW | <=0.02 [A6] | mW | WL-11, MR-008 | Low |
| BM-21 | OURS | Target: module ASP | Two-die module | n/a | n/a | 12 | USD | n/a | n/a | MR-006 | Low |
| BM-22 | COMP-panasonic-grid-eye-amg8833 | Vendor datasheet: NETD typ at 10 frames/s, 4 centre pixels (WL-06 basis) | n/a | n/a | n/a | 0.16 | K | 0.16 [A3] | K | [S25] | Medium |
| BM-23 | COMP-panasonic-grid-eye-amg8833 | Vendor datasheet: NETD typ at 1 frame/s, 4 centre pixels (WL-06 basis) | n/a | n/a | n/a | 0.05 | K | 0.158 [A3] | K | [S25] | Low |
| BM-24 | COMP-panasonic-grid-eye-amg8833 | Vendor datasheet: sleep current typ, output and reading not possible, 3.3 V (WL-11 basis) | n/a | n/a | n/a | 0.2 | mA | 0.66 [A2] | mW | [S25] | Medium |
| BM-25 | COMP-melexis-mlx90642 | Derived supply power typ incl. sensor die, 3.3 V x 28 mA typ (WL-10 basis) | n/a | n/a | n/a | 92.4 | mW | n/a | n/a | [S26] [A2] | Medium |
| BM-26 | COMP-melexis-mlx90642 | Vendor datasheet: sleep current typ (max 5 µA), frame lost (WL-11 basis) | n/a | n/a | n/a | 2 | uA | 6.6 [A2] | uW | [S26] | Medium |
| BM-27 | COMP-melexis-mlx90640 | Vendor datasheet Table 14: NETD average at 1 Hz, BAB 55° FOV, all pixels, To = Ta = 25 °C (WL-06 basis) | n/a | n/a | n/a | 0.25 | K | 0.791 [A3] | K | [S9] | Low |
| BM-28 | COMP-melexis-mlx90640 | Vendor datasheet: pixel absolute accuracy, zone 1, BAA, frame ±1 °C plus non-uniformity ±0.5 °C, settled isothermal, Ta 0 to 50 °C, To 0 to 100 °C (WL-05 basis) | n/a | n/a | n/a | 1.5 | degC | n/a | n/a | [S9] | Medium |
| BM-29 | COMP-melexis-mlx90642 | Vendor datasheet: pixel absolute accuracy, zone 1, BCA, frame ±1 °C plus ±0.5 °C, settled isothermal, Ta 0 to 50 °C, To 0 to 75 °C (WL-05 basis) | n/a | n/a | n/a | 1.5 | degC | n/a | n/a | [S26] | High |
| BM-30 | COMP-omron-d6t-44l-06 | Vendor brochure: NETD, sampling rate not stated (WL-06 basis) | n/a | n/a | n/a | 0.14 | K | n/a | n/a | [S14] | Medium |
| BM-31 | COMP-milesight-vs351 | Vendor datasheet: detection rate, single person, up to (WL-01 basis) | n/a | n/a | n/a | <=99 | % | n/a | n/a | [S23] | Low |

## Not comparable yet

- Presence and count (BM-14, BM-15): no competitor component publishes a presence or count result. Panasonic, Melexis, Heimann and Omron sensors output temperatures and leave analytics to the host [S25], [S4], [S9], [S26], [S14]. BM-13 and BM-31 are a finished node's "detection rate" (up to 95% for multiple people, up to 99% for a single person, ceiling mount up to 3.0 m, PIR-assisted) and not the WL-03 room count of 0 to 5 people or the WL-01 seated-person rate, so Normalized stays `n/a` [S23]. The earlier "80 to 90%" doorway count claim is not in the datasheet and was removed.
- Accuracy (BM-02, BM-11, BM-28, BM-29, BM-12 against BM-16): the Grid-EYE ±2.5 °C is a typical value with no stated conditions [S25], the Melexis ±1.5 °C is a pixel absolute accuracy for settled isothermal scenes over a stated region [S9], [S26], the D6T ±1.5 °C is a maximum at three Tx/Ta points and ±3.0 °C at a fourth [S14], and the PAF9701C1 figure is a seller claim; ranges and conditions differ from WL-16's 0 to 80 °C (pilot WL-05 is ±3 °C over 0 to 100 °C), so the figures are shown side by side but not restated. A typical value is not a limit, so BM-16 (a limit target) is not "parity" with BM-02.
- Power (BM-03, BM-06, BM-08, BM-25 against BM-19): competitor values include the thermopile die and are derived from supply current at an unstated frame rate; WL-10 excludes the sensor die [A2]. Sleep power (BM-20) now has two competitor figures, BM-24 (0.66 mW, normal sleep, output not possible) and BM-26 (6.6 µW, frame lost); neither states data retention, whereas BM-20 keeps state, so they are not like for like [S25], [S26].
- NETD (BM-05, BM-07, BM-10, BM-22, BM-23, BM-27, BM-30 against BM-17): the pixel populations differ (Grid-EYE centre 4 pixels, Melexis all-pixel averages) [A7]; vendor values are at 1, 2 or 10 Hz and some are labelled "estimated" [S4]; the 10 frames/s restatement is first order [A3] and ignores resolution (32x24 pixels, each smaller) and optics. BM-23 is consistent with BM-22: 0.05 K at 1 frame/s restates to 0.158 K against 0.16 K stated at 10 frames/s. BM-30 states no sampling rate and is not restated. BM-17 is a production target; the pilot die has no front end (WL-06 note).
- MLX90641, HTPA16x16d and HTPA32x32d rows are not benchmarked: not scored, or the source was a third-party listing (see `competitors.md` Gaps and conflicts).
- Prices (BM-04, BM-09, BM-21) are distributor listings against a modelled ASP; volume and date differ, so no ratio is formed.

## Sources

- [S4] Heimann Sensor GmbH, "HTPA8x8d Infrared Thermopile Array Sensor" overview, Rev.03 of 15.02.2016, https://azimp.ru/upload/pdf-static/Heimann%20Sensor/matrix/Overview-HTPA8x8d_Rev3.pdf (accessed 2026-12-15; third-party mirror, vendor URL returned 404)
- [S9] Melexis, "MLX90640 32x24 IR array Datasheet", Revision 11, 3 August 2018, https://cdn.sparkfun.com/assets/3/1/c/6/f/MLX90640-Datasheet.pdf (accessed 2026-12-15; Melexis document hosted by SparkFun)
- [S14] Omron Electronic Components, "D6T Series MEMS Thermal IR Sensor" (two-page brochure), printed 5/2013, https://www.farnell.com/datasheets/1788363.pdf (accessed 2026-12-15; Farnell-hosted copy of the Omron document)
- [S15] Hackster.io, "Pesky Products' PAF9701C1 Breakout", undated, https://www.hackster.io/news/pesky-products-paf9701c1-breakout-is-a-cheap-energy-efficient-introduction-to-thermal-imaging-b3db19dbec18 (accessed 2026-12-14)
- [S20] DigiKey, "AMG8833 Panasonic Grid-EYE" listing, undated, https://www.digikey.com/en/products/detail/panasonic-electronic-components/AMG8833/22230191 (accessed 2026-12-15; seen via search summary)
- [S21] DigiKey, "MLX90640ESF-BAB-000-SP" listing, undated, https://www.digikey.com/en/products/detail/melexis-technologies-nv/MLX90640ESF-BAB-000-SP/8638466 (accessed 2026-12-15; seen via search summary)
- [S23] Milesight, "VS350 Datasheet" covering the VS351, undated (file name V1.0), https://www.m2mgermany.de/shop/media/webshop_dl/Milesight/7480_VS351%20Datasheet%20V1.0.pdf (accessed 2026-12-15; distributor-hosted copy of the Milesight document)
- [S25] Panasonic Industry, "Infrared Array Sensor Grid-EYE, Surface Mount Type, AMG88xx (High performance type)" datasheet, characteristics dated 10 February 2023, legal pages 10 May 2024, https://industrial.panasonic.com/cdbs/www-data/pdf/ADI8000/ADI8000C66.pdf (accessed 2026-12-15; vendor-hosted)
- [S26] Melexis, "MLX90642 32x24 InfraRed (IR) array Datasheet", Datasheet Rev 003, 19 March 2025, https://www.melexis.com/-/media/files/documents/datasheets/mlx90642-datasheet-melexis.pdf (accessed 2026-12-15; vendor-hosted)

## Assumptions

- [A1] Normalized equals the selectable sensor output rate of 10 frames/s [S25], the same unit as WL-04 (frames processed per second); the sensor outputs frames but does no analytics, so this only shows the rate is available.
- [A2] Power (mW) is supply voltage times current: 3.3 V x 4.5 mA = 14.85 mW rounded to 15 [S25]; 3.3 V x 4 mA = 13.2 mW [S4]; 3.3 V x 20 mA typ = 66 mW and 3.3 V x 25 mA max = 82.5 mW [S9]; 3.3 V x 28 mA typ = 92.4 mW [S26]. Sleep: 3.3 V x 0.2 mA = 0.66 mW [S25]; 3.3 V x 2 µA = 6.6 µW [S26]. Frame rate and conditions are mostly unstated and the sensor die is included, so not comparable with WL-10 or WL-11.
- [A3] NETD restated to 10 frames/s as NETD x sqrt(10 Hz / vendor frame rate), assuming noise bandwidth scales with frame rate: 0.1 K x sqrt(10 / 1) = 0.316 K [S4]; 0.14 K x sqrt(10 / 1) = 0.443 K and 0.25 K x sqrt(10 / 1) = 0.791 K [S9]; 0.08 K x sqrt(10 / 2) = 0.179 K [S26]; 0.05 K x sqrt(10 / 1) = 0.158 K and 0.16 K at 10 frames/s unscaled [S25]. First order only, pixel size and optics not corrected; scaled rows are Low or Medium as stated in Method.
- [A4] Normalized price equals the listed distributor price at the stated quantity, no currency or date adjustment.
- [A5] Unit `degC` is a temperature accuracy in degrees Celsius, unit `K` is NETD in kelvin (a 0.14 °C NETD is 0.14 K), and `uW`, `mW`, `uA` and `mA` are microwatts, milliwatts, microamperes and milliamperes as in the lint vocabulary.
- [A6] OURS Normalized values restate the target in the basis unit (10 frames/s unchanged; 20 uW = 0.02 mW by `normalize.py convert`), no scaling.
- [A7] Pixel population behind NETD: Grid-EYE gives the 4 centre pixels at 10 and 1 frames/s [S25], which is the quietest region of the array and probably better than an all-pixel average; the Melexis figures are all-pixel averages (Tables 14 and 21), and the headline figures (0.1 K, 65 mK) are best-case minima that are not used [S9], [S26]. Basis choice for the scorecard: use the datasheet's stated typical or average value at the best-listed variant, and flag Grid-EYE as a centre-pixel best case. An all-pixel Grid-EYE value is not published.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | competitive-analyst | First draft: 21 benchmark rows normalised to WL- use-case rows |
| 0.2 | 2026-12-15 | competitive-analyst | As-of date set to 2026-12-15 |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
| 1.1 | 2026-12-15 | competitive-analyst | OURS accuracy row BM-16 moved from pilot WL-05 (±3 °C) to production WL-16 (±2.5 °C, parity with Grid-EYE) |
| 2.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
| 2.1 | 2026-12-15 | competitive-analyst | ECO-001, from `docs/research/datasheet-verification-2026-12-15.md`: BM-01 to BM-03, BM-05 to BM-08, BM-10, BM-11, BM-13 corrected from vendor datasheets; BM-22 to BM-31 added (Grid-EYE NETD and sleep, MLX90640 BAB and pixel accuracy, MLX90642 power, sleep and accuracy, D6T NETD, VS351 single-person rate); NETD pixel basis [A7]; "parity" wording removed |
