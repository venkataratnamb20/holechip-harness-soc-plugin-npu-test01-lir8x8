# Benchmarks: LIR 8x8 thermopile infrared array temperature-sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-BENCHMARKS | 2.0 | Approved | 2026-12-15 | competitive-analyst |

Project: lir · Segment: edge (low-resolution thermopile sensing, commercial) · As of: 2026-12-15

## Method

- No public benchmark suite covers thermal-array presence, counting or temperature accuracy: MLPerf Tiny has no thermal or infrared task, and its person-detection task uses visible-light images (`workload-catalogue.md`, its [S1]). So every row is a vendor or distributor claim, normalised to the `WL-` use-case rows, and the Scenario column is `n/a`.
- Each row keeps the raw Result and Unit as the source gives them. Normalized restates the result on the basis of the matching `WL-` row, or is `n/a` when the conditions differ.
- Derived values carry an `[A#]` naming their inputs. NETD is restated from the vendor's frame rate to 10 frames/s by a first-order rule [A3].
- Confidence: Medium = vendor claim without full conditions; Low = distributor or third-party figure, an estimate, a restated value or a figure the vendor labels "estimated". Scaling or combining conditions lowers a row one level.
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
| BM-01 | COMP-panasonic-grid-eye-amg8833 | Vendor page: selectable frame rate (WL-04 basis) | n/a | n/a | n/a | 10 | frames/s | 10 [A1] | frames/s | [S1] | Medium |
| BM-02 | COMP-panasonic-grid-eye-amg8833 | Distributor listing: object temperature accuracy, high gain 0 to 80 °C (WL-05 basis) | n/a | n/a | n/a | 2.5 | degC | n/a | n/a | [S3] | Low |
| BM-03 | COMP-panasonic-grid-eye-amg8833 | Derived supply power incl. sensor die, 3.3 V x 4.5 mA (WL-10 basis) | n/a | n/a | n/a | 15 | mW | n/a | n/a | [S2] [A2] | Low |
| BM-04 | COMP-panasonic-grid-eye-amg8833 | Distributor price at 1000 units, tape and reel (MR-006 basis) | n/a | n/a | n/a | 18.43 | USD | 18.43 [A4] | USD | [S20] | Low |
| BM-05 | COMP-heimann-sensor-htpa8x8d | Vendor overview: NETD (estimated) at 1 Hz (WL-06 basis) | n/a | 16-bit ADC | n/a | 0.1 | K | 0.316 [A3] | K | [S4] | Low |
| BM-06 | COMP-heimann-sensor-htpa8x8d | Derived supply power incl. sensor die, 3.3 V x 4 mA (WL-10 basis) | n/a | 16-bit ADC | n/a | 13 | mW | n/a | n/a | [S4] [A2] | Low |
| BM-07 | COMP-melexis-mlx90640 | Vendor page: NETD (RMS) at 1 Hz, 32x24 (WL-06 basis) | n/a | n/a | n/a | 0.1 | K | 0.316 [A3] | K | [S8] | Low |
| BM-08 | COMP-melexis-mlx90640 | Derived supply power bound incl. sensor die, 3.3 V x below 23 mA (WL-10 basis) | n/a | n/a | n/a | <76 | mW | n/a | n/a | [S9] [A2] | Low |
| BM-09 | COMP-melexis-mlx90640 | Distributor price at 100 units (MR-006 basis) | n/a | n/a | n/a | 28.4 | USD | 28.4 [A4] | USD | [S21] | Low |
| BM-10 | COMP-melexis-mlx90642 | Vendor press release: NETD at 2 Hz, 32x24 (WL-06 basis) | n/a | n/a | n/a | 0.065 | K | 0.145 [A3] | K | [S13] | Low |
| BM-11 | COMP-omron-d6t-44l-06 | Application note: accuracy max at Tx 45 °C, Ta 45 °C, 5 V (WL-05 basis) | n/a | n/a | n/a | 3 | degC | n/a | n/a | [S14] | Low |
| BM-12 | COMP-eps-global-paf9701c1 | Breakout seller: accuracy, -20 to 380 °C range (WL-05 basis) | n/a | n/a | n/a | 1 | degC | n/a | n/a | [S15] | Low |
| BM-13 | COMP-milesight-vs351 | Vendor datasheet: bidirectional doorway count accuracy, upper end of 80 to 90% (WL-03 basis) | n/a | n/a | n/a | 90 | % | n/a | n/a | [S23] | Low |
| BM-14 | OURS | Target: presence detection rate, seated person at 3 m | Background subtraction | 16-bit fixed point | n/a | >=95 | % | n/a | n/a | WL-01, MR-001 | Low |
| BM-15 | OURS | Target: exact people-count rate, 0 to 5 people | Threshold plus labelling | 16-bit fixed point | n/a | >=90 | % | n/a | n/a | WL-03, MR-002 | Low |
| BM-16 | OURS | Target: production absolute temperature accuracy over 0 to 80 °C | Per-pixel calibration | 16-bit fixed point | n/a | 2.5 | degC | n/a | n/a | WL-16, MR-014 | Low |
| BM-17 | OURS | Target: NETD at 10 frames/s, production front end | Front end and ADC | 16-bit ADC | n/a | <=0.25 | K | n/a | n/a | WL-06, MR-009 | Low |
| BM-18 | OURS | Target: frames processed on-chip | Calibration, presence, count | 16-bit fixed point | n/a | >=10 | frames/s | >=10 [A6] | frames/s | WL-04 | Low |
| BM-19 | OURS | Target: average SoC power, sensor die excluded | Production SoC | 16-bit | n/a | <=5 | mW | n/a | n/a | WL-10, MR-008 | Low |
| BM-20 | OURS | Target: sleep power, state kept | Wake timer | n/a | n/a | <=20 | uW | <=0.02 [A6] | mW | WL-11, MR-008 | Low |
| BM-21 | OURS | Target: module ASP | Two-die module | n/a | n/a | 12 | USD | n/a | n/a | MR-006 | Low |

## Not comparable yet

- Presence and count (BM-14, BM-15): no competitor component publishes a presence or count result. Panasonic, Melexis, Heimann and Omron sensors output temperatures and leave analytics to the host [S1], [S8], [S24]. BM-13 is a finished doorway-counting node (bidirectional crossings, 2.7 m mount, an 80 to 90% range) and not the WL-03 room count of 0 to 5 people, so Normalized stays `n/a`.
- Accuracy (BM-02, BM-11, BM-12 against BM-16): ranges and conditions differ (0 to 80 °C high gain, a 45 °C test point, -20 to 380 °C) from WL-16's 0 to 80 °C (pilot WL-05 is ±3 °C over 0 to 100 °C), and one is a seller's claim, so the figures are shown side by side but not restated.
- Power (BM-03, BM-06, BM-08 against BM-19): competitor values include the thermopile die and are derived from supply current at unstated frame rate; WL-10 excludes the sensor die [A2]. Sleep power (BM-20) has no competitor figure in any source read.
- NETD (BM-05, BM-07, BM-10 against BM-17): vendor values are at 1 or 2 Hz and some are labelled "estimated" [S4]; the 10 frames/s restatement is first order [A3] and ignores the MLX90640 and MLX90642 resolution (32x24 pixels, each smaller). BM-17 is a production target; the pilot die has no front end (WL-06 note).
- Grid-EYE and D6T NETD, and all HTPA16x16d, HTPA32x32d and MLX90641 rows, are not benchmarked: no stated NETD under conditions, or the source was a third-party listing (see `competitors.md` Gaps and conflicts).
- Prices (BM-04, BM-09, BM-21) are distributor listings against a modelled ASP; volume and date differ, so no ratio is formed.

## Sources

- [S1] Panasonic Industry Europe, "IR Thermopile Array Sensor - Grid-EYE" product page, undated, https://industry.panasonic.eu/products/components/sensors/ir-thermophile-array-sensor-grid-eye (accessed 2026-12-14)
- [S2] SparkFun, "Grid-EYE Infrared Array Breakout - AMG8833 (Qwiic)" SEN-14607, undated, https://www.sparkfun.com/products/14607 (accessed 2026-12-14)
- [S3] Mouser, "Panasonic Grid-EYE Infrared Array Sensors" listing, undated, https://www.mouser.in/en/new/panasonic/panasonic-grid-eye-infrared-array-sensors/ (accessed 2026-12-14; seen via search summary)
- [S4] Heimann Sensor, "Overview HTPA8x8d Rev3", undated, mirror at https://azimp.ru/upload/pdf-static/Heimann Sensor/matrix/Overview-HTPA8x8d_Rev3.pdf (accessed 2026-12-14; seen via search summary)
- [S8] Melexis, MLX90640 product page and flyer, undated, https://melexis.com/mlx90640 (accessed 2026-12-14; seen via search summary)
- [S9] Melexis, MLX90640 datasheet copy, undated, https://cdn.sparkfun.com/assets/3/1/c/6/f/MLX90640-Datasheet.pdf (accessed 2026-12-14; seen via search summary)
- [S13] Melexis, "Melexis Redefines Thermographic Sensing with the MLX90642 32x24 IR Array", 10 April 2025, https://www.melexis.com/en/news/2025/10apr2025-melexis-redefines-thermographic-sensing-with-the-mlx90642-32x24-ir-array (accessed 2026-12-14; seen via search summary)
- [S14] Omron, "D6T MEMS thermal sensor application note A284-E1", 2013, https://components.omron.com/eu-en/ds_related_pdf/A284-E1.pdf (accessed 2026-12-14; seen via search summary)
- [S15] Hackster.io, "Pesky Products' PAF9701C1 Breakout", undated, https://www.hackster.io/news/pesky-products-paf9701c1-breakout-is-a-cheap-energy-efficient-introduction-to-thermal-imaging-b3db19dbec18 (accessed 2026-12-14)
- [S20] DigiKey, "AMG8833 Panasonic Grid-EYE" listing, undated, https://www.digikey.com/en/products/detail/panasonic-electronic-components/AMG8833/22230191 (accessed 2026-12-15; seen via search summary)
- [S21] DigiKey, "MLX90640ESF-BAB-000-SP" listing, undated, https://www.digikey.com/en/products/detail/melexis-technologies-nv/MLX90640ESF-BAB-000-SP/8638466 (accessed 2026-12-15; seen via search summary)
- [S23] Milesight, "VS350/VS351 Datasheet V1.0", undated, https://www.m2mgermany.de/shop/media/webshop_dl/Milesight/7480_VS351%20Datasheet%20V1.0.pdf (accessed 2026-12-15; seen via search summary)
- [S24] Farnell UK, "D6T-32L-01A Omron MEMS thermal sensor" listing, undated, https://uk.farnell.com/omron/d6t-32l-01a/mems-thermal-sensor-0-to-200deg/dp/3406468 (accessed 2026-12-15; seen via search summary)

## Assumptions

- [A1] Normalized equals the selectable sensor output rate of 10 frames/s [S1], the same unit as WL-04 (frames processed per second); the sensor outputs frames but does no analytics, so this only shows the rate is available.
- [A2] Power (mW) is supply voltage times current: 3.3 V x 4.5 mA = 14.85 mW rounded to 15 [S2]; 3.3 V x 4 mA = 13.2 mW [S4]; 3.3 V x 23 mA = 75.9 mW upper bound [S9]. Frame rate and conditions are unstated and the sensor die is included, so not comparable with WL-10.
- [A3] NETD restated to 10 frames/s as NETD x sqrt(10 Hz / vendor frame rate), assuming noise bandwidth scales with frame rate: 0.1 K x sqrt(10 / 1) = 0.316 K; 0.065 K x sqrt(10 / 2) = 0.145 K. First order only, pixel size and optics not corrected; confidence Low.
- [A4] Normalized price equals the listed distributor price at the stated quantity, no currency or date adjustment.
- [A6] OURS Normalized values restate the target in the basis unit (10 frames/s unchanged; 20 uW = 0.02 mW by `normalize.py convert`), no scaling.
- [A5] Unit `degC` is a temperature accuracy in degrees Celsius, unit `K` is NETD in kelvin, and `uW` and `mW` are microwatts and milliwatts as in the lint vocabulary.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | competitive-analyst | First draft: 21 benchmark rows normalised to WL- use-case rows |
| 0.2 | 2026-12-15 | competitive-analyst | As-of date set to 2026-12-15 |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
| 1.1 | 2026-12-15 | competitive-analyst | OURS accuracy row BM-16 moved from pilot WL-05 (±3 °C) to production WL-16 (±2.5 °C, parity with Grid-EYE) |
| 2.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
