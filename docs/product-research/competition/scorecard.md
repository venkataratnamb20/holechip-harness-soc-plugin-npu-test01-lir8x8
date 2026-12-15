# Competitor scorecard: LIR 8x8 thermopile infrared array temperature-sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-SCORECARD | 2.0 | Approved | 2026-12-15 | competitive-analyst |

Project: lir · Segment: smart building and HVAC occupancy; appliance overheat (edge) · Profile: edge

## Method

- Products: seven `COMP-` IDs from `competitors.md` that sell into low-resolution thermopile sensing, plus `OURS`. Not scored, only listed in the brief: COMP-heimann-sensor-htpa16x16d, COMP-heimann-sensor-htpa32x32d, COMP-melexis-mlx90641, COMP-omron-d6t-32l-01a and COMP-terabee-teraranger-evo-thermal-33 (all Low confidence or other resolution classes).
- Criteria set: a custom set for an 8x8 thermal sensor SoC, because the skill has no thermal set [A1]. Weights follow the MRD priorities and were fixed before scoring [A2].
- Scores: 0 to 10. Quantitative criteria use `10 x best / value` (lower is better) on values from `benchmarks.md`; qualitative criteria use the rubric anchors in [A3]. A competitor with no published value gets a neutral 5.
- `OURS` is scored from the `WL-` and `MR-` targets only and has evidence confidence Low.
- Evidence confidence multiplies each weighted total [A4].

## Scorecard

| Criterion | Weight | COMP-panasonic-grid-eye-amg8833 | COMP-heimann-sensor-htpa8x8d | COMP-melexis-mlx90640 | COMP-melexis-mlx90642 | COMP-omron-d6t-44l-06 | COMP-eps-global-paf9701c1 | COMP-milesight-vs351 | OURS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| On-sensor answers (presence, count, alarm) | 0.25 | 1 | 1 | 1 | 1 | 1 | 1 | 6 | 8 |
| Temperature accuracy | 0.12 | 4 | 5 | 10 | 5 | 3.3 | 10 | 5 | 4 |
| Noise (NETD at 10 frames/s) | 0.12 | 5 | 4.6 | 4.6 | 10 | 5 | 5 | 5 | 5.8 |
| Frame rate and readout | 0.10 | 7 | 8 | 8 | 8 | 5 | 9 | 5 | 7 |
| Power | 0.12 | 8.9 | 10 | 1.7 | 5 | 5.3 | 8 | 5 | 9 |
| Privacy (result-only mode) | 0.06 | 0 | 0 | 0 | 0 | 0 | 0 | 5 | 8 |
| Host integration | 0.08 | 8 | 6 | 7 | 7 | 5 | 6 | 4 | 7 |
| Cost and availability | 0.10 | 6.5 | 5 | 4.2 | 5 | 5 | 5 | 5 | 7 |
| Openness and ecosystem | 0.05 | 6 | 5 | 8 | 7 | 4 | 3 | 3 | 5 |

## Score basis

| Criterion | COMP-panasonic-grid-eye-amg8833 | COMP-heimann-sensor-htpa8x8d | COMP-melexis-mlx90640 | COMP-melexis-mlx90642 | COMP-omron-d6t-44l-06 | COMP-eps-global-paf9701c1 | COMP-milesight-vs351 | OURS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| On-sensor answers | temperature frame only [A3] | temperature frame only [A3] | temperature frame only [A3] | temperature frame only [A3] | temperature output only [A3] | temperature frame only [A3] | BM-13: counts on device, doorway use, 80 to 90% [A3] | WL-01, WL-03, WL-07, MR-001, MR-002, MR-004 |
| Temperature accuracy | BM-02: 2.5 degC, 10 x 1 / 2.5 [A5] | not published, neutral | competitors.md: about 1 degC typ, 10 [A5] | not read, neutral | BM-11: 3 degC, 10 x 1 / 3 | BM-12: 1 degC seller claim, 10 [A5] | not published, neutral | BM-16, WL-16, MR-003, MR-014: production target 2.5 degC, 10 x 1 / 2.5 [A5] |
| Noise (NETD at 10 frames/s) | not published, neutral | BM-05: 0.316 K, 10 x 0.145 / 0.316 | BM-07: 0.316 K | BM-10: 0.145 K (best) | not published, neutral | not published, neutral | not published, neutral | BM-17, WL-06, MR-009: 0.25 K, 10 x 0.145 / 0.25 |
| Frame rate and readout | BM-01: 10 frames/s, I2C [A3] | competitors.md: up to 89 Hz [A3] | competitors.md: 0.5 to 64 Hz [A3] | competitors.md: 2 to 16 Hz [A3] | not published, neutral | competitors.md: 360 Hz report rate, seller [A3] | not published, neutral | BM-18, WL-04, WL-12, MR-005 |
| Power | BM-03: 15 mW, 10 x 13.2 / 14.85 [A6] | BM-06: 13 mW (best) [A6] | BM-08: below 76 mW, 10 x 13.2 / 75.9 [A6] | not published, neutral | competitors.md: 25 mW, 10 x 13.2 / 25 [A6] | seller claims under half of Grid-EYE run power, rubric 8 [A6] | not published, neutral | BM-19, BM-20, WL-10, WL-11, MR-008 [A6] |
| Privacy (result-only mode) | frames only [A3] | frames only [A3] | frames only [A3] | frames only [A3] | frames only [A3] | frames only [A3] | counts reported; frame readout not stated [A3] | MR-007 (Should) |
| Host integration | competitors.md: I2C, 3.3 V, SMD [A3] | competitors.md: I2C, TO-46 [A3] | competitors.md: I2C, 3.3 V, TO-39, library [A3] | competitors.md: I2C, pin compatible with MLX90640 [A3] | competitors.md: I2C at 5 V levels [A3] | competitors.md: I2C and UART [A3] | competitors.md: LoRaWAN node, not a component [A3] | WL-12, MR-005: I2C plus interrupt |
| Cost and availability | BM-04: $18.43 at 1000, 10 x 12 / 18.43 [A7] | no public price, neutral | BM-09: $28.40 at 100, 10 x 12 / 28.4 [A7] | no public price, neutral | no public price, neutral | breakout no longer sold, chip on request, neutral | no public price, neutral | BM-21, MR-006: ASP target, capped at 7 [A7] |
| Openness and ecosystem | many open libraries and breakouts [A3] | developer sets, closed [A3] | open API library, widely used [A3] | Melexis library, pin compatible [A3] | closed [A3] | small [A3] | closed [A3] | MR-016 (host driver and example code, Should) and the MRD openness differentiator (open flow, Apache-2.0 templates); no driver ecosystem yet [A3] |

## Evidence confidence

| Product | Confidence | Basis |
| --- | --- | --- |
| COMP-panasonic-grid-eye-amg8833 | Medium | competitors.md row; vendor page, distributor accuracy and price, derived power |
| COMP-heimann-sensor-htpa8x8d | Medium | competitors.md row; vendor overview via a mirror, NETD labelled estimated |
| COMP-melexis-mlx90640 | Medium | competitors.md row; vendor page seen via search summary |
| COMP-melexis-mlx90642 | Medium | competitors.md row; vendor press release, NETD is a claim |
| COMP-omron-d6t-44l-06 | Low | competitors.md row; 2013 application note, partly illegible |
| COMP-eps-global-paf9701c1 | Low | competitors.md row; distributor and seller claims, maker unconfirmed |
| COMP-milesight-vs351 | Low | competitors.md row; vendor datasheet seen via search summary, finished node |
| OURS | Low | targets from WL-01 to WL-16 and MR-001 to MR-017; no performance model or silicon yet |

## Confidence multipliers

Default multipliers of the competitor-scorecard skill [A4]; change a value here and rerun `scorecard.py totals --write`.

| Confidence | Multiplier |
| --- | --- |
| High | 1.00 |
| Medium | 0.85 |
| Low | 0.70 |

## Segment weight profiles

Edge weight is the project profile. Embedded weight is a sensitivity view for a battery-node buyer who weights power and cost higher [A2].

| Criterion | Edge weight | Embedded weight |
| --- | --- | --- |
| On-sensor answers (presence, count, alarm) | 0.25 | 0.20 |
| Temperature accuracy | 0.12 | 0.10 |
| Noise (NETD at 10 frames/s) | 0.12 | 0.10 |
| Frame rate and readout | 0.10 | 0.05 |
| Power | 0.12 | 0.25 |
| Privacy (result-only mode) | 0.06 | 0.05 |
| Host integration | 0.08 | 0.08 |
| Cost and availability | 0.10 | 0.12 |
| Openness and ecosystem | 0.05 | 0.05 |

## MVP comparison

The MRD scales the pilot on purpose: sensor, front end and ADC are off-chip, and pilot accuracy is relaxed to ±3 °C (MRD MVP scope). The pilot is judged on WL-12 to WL-15 and not on these criteria.

| Criterion | MVP scaled | Normalised basis |
| --- | --- | --- |
| Temperature accuracy | yes | n/a (set by the external sensor and ADC in the pilot) |
| Noise (NETD at 10 frames/s) | yes | n/a (no front end on the pilot die, WL-06 note) |
| Power | yes | absolute mW, production target compared |
| Host integration | no | absolute |

| KPI | Basis | OURS MVP absolute | OURS MVP normalised | Best competitor | Competitor normalised | Source |
| --- | --- | --- | --- | --- | --- | --- |
| Power incl. front end | mW at 3.3 V | 5 (production target, BM-19) | n/a | COMP-heimann-sensor-htpa8x8d | 13 mW [A6] | BM-19, BM-06 |
| NETD at 10 frames/s | K | 0.25 (production target, BM-17) | n/a | COMP-melexis-mlx90642 | 0.145 K [A8] | BM-17, BM-10 |

## Weighted totals

Generated by `scorecard.py totals` from the Scorecard table; do not edit by hand. Raw total is the sum of weight times score; adjusted total is the raw total times the evidence-confidence multiplier of the product's confidence level [A4]; rank follows the adjusted total.

| Rank | Product | Raw total | Confidence | Multiplier | Adjusted total |
| --- | --- | --- | --- | --- | --- |
| 1 | OURS | 6.95 | Low | 0.70 | 4.86 |
| 2 | COMP-melexis-mlx90642 | 4.86 | Medium | 0.85 | 4.13 |
| 3 | COMP-panasonic-grid-eye-amg8833 | 4.69 | Medium | 0.85 | 3.98 |
| 4 | COMP-heimann-sensor-htpa8x8d | 4.63 | Medium | 0.85 | 3.94 |
| 5 | COMP-melexis-mlx90640 | 4.39 | Medium | 0.85 | 3.73 |
| 6 | COMP-milesight-vs351 | 5.07 | Low | 0.70 | 3.55 |
| 7 | COMP-eps-global-paf9701c1 | 5.04 | Low | 0.70 | 3.53 |
| 8 | COMP-omron-d6t-44l-06 | 3.48 | Low | 0.70 | 2.44 |

### Adjusted totals by segment profile

| Product | Edge | Embedded |
| --- | --- | --- |
| OURS | 4.86 | 5.06 |
| COMP-melexis-mlx90642 | 4.13 | 4.13 |
| COMP-panasonic-grid-eye-amg8833 | 3.98 | 4.59 |
| COMP-heimann-sensor-htpa8x8d | 3.94 | 4.58 |
| COMP-melexis-mlx90640 | 3.73 | 3.36 |
| COMP-milesight-vs351 | 3.55 | 3.51 |
| COMP-eps-global-paf9701c1 | 3.53 | 3.77 |
| COMP-omron-d6t-44l-06 | 2.44 | 2.66 |

## Sources

- [S1] `docs/product-research/competition/competitors.md` (Competitor table, confidence per product)
- [S2] `docs/product-research/competition/benchmarks.md` (Normalized results behind the scores)

## Assumptions

- [A1] Criteria set: custom for a thermal-array sensor SoC. The competitor-scorecard skill defines no thermal set, so the set mirrors the MRD market requirements MR-001 to MR-013 and the ranked success criteria in the workload catalogue (answers first, then fit, power, frame rate).
- [A2] Weights: on-sensor answers 0.25 because WL success criterion 1 and MR-001, MR-002, MR-004 are `Must`; accuracy 0.12 (MR-003, MR-014); noise 0.12 (MR-009); frame rate and readout 0.10 (MR-005, WL-04, WL-12); power 0.12 (MR-008, WL-10, WL-11); privacy 0.06 (MR-007, Should); host integration 0.08 (MR-005); cost 0.10 (MR-006, Must); openness 0.05. Fixed before scoring and not changed after seeing totals. Embedded column is a sensitivity view only.
- [A3] Rubric anchors for qualitative criteria. On-sensor answers: 0 = no temperature output, 1 = calibrated temperatures only, 5 = a count or flag but not both, 10 = presence, count and alarm on the sensor with stated accuracy. Frame rate and readout: 5 = 1 to 10 frames/s or not published, 7 = 10 frames/s, 8 = 16 to 100 frames/s, 9 = 100 frames/s or more. Privacy: 0 = frames only, 5 = results output with frame option unclear, 10 = result-only mode documented. Host integration: 10 = I2C plus interrupt at 3.3 V as a drop-in for Grid-EYE hosts, 5 = I2C at another voltage or form factor, 3 = non-component. Openness: 0 = closed, 5 = vendor library, 10 = open RTL plus an ecosystem.
- [A4] Evidence-confidence multipliers High 1.00, Medium 0.85, Low 0.70 are the skill's configurable default, not an industry standard.
- [A5] Accuracy score = 10 x 1 degC / value, with 1 degC as best because MLX90640 states about 1 degC typical and the PAF9701C1 seller claims 1 degC; ranges and conditions differ across sources (benchmarks.md Not comparable yet), so treat as indicative.
- [A6] Power score = 10 x 13.2 mW / value, the best derived figure (HTPA8x8d) over the derived competitor values; competitor power includes the thermopile die and the vendors' own readout, OURS covers the readout SoC only and the thermopile die is passive, so OURS 5 mW is scored 9, capped one point below the formula because the front end and ADC exist only in production (WL-06, WL-10) and the sleep figure of 0.02 mW (BM-20) has no competitor value.
- [A7] Cost score = 10 x 12 USD / price: Grid-EYE $18.43 at 1000 gives 6.5, MLX90640 $28.40 at 100 gives 4.2 (different volumes). OURS ASP of USD 12 is a target (MR-006, market sizing) and is scored 7, not 10, until a cost model backs it; neutral 5 for parts without a public price.
- [A8] NETD at 10 frames/s restated first order from vendor figures in benchmarks.md [A3 there]; the best value 0.145 K is a vendor claim (BM-10).

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | competitive-analyst | First draft: nine criteria, seven competitors plus OURS |
| 0.2 | 2026-12-15 | competitive-analyst | As-of date 2026-12-15; OURS openness basis cites MR-016; confidence basis updated to WL-01 to WL-16 and MR-001 to MR-017; scores unchanged |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
| 1.1 | 2026-12-15 | competitive-analyst | OURS accuracy scored from the production row WL-16 (±2.5 °C, score 3.3 to 4) for consistency with noise and power; Weighted totals regenerated |
| 2.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
