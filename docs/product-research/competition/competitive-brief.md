# Competitive brief: LIR 8x8 thermopile infrared array temperature-sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-COMPETITIVE-BRIEF | 2.1 | Draft | 2026-12-15 | competitive-analyst |

Project: lir · Segment: smart building and HVAC occupancy; appliance overheat (edge) · MVP scale: pilot with off-chip sensor, front end and ADC, accuracy relaxed to ±3 °C (WL-05, MRD MVP scope) · As of: 2026-12-15

ECO-001 (2026-12-15): figures corrected from the vendor datasheets read that day [S4]; scores, totals, gaps and differentiator evidence below are recomputed from the revised scorecard [S2].

## Landscape

- Twelve products sell into low-resolution thermopile sensing in `competitors.md` [S1]; seven are scored with `OURS` [S2]. Confidence is now two High (MLX90641, MLX90642), five Medium (Grid-EYE, HTPA8x8d, MLX90640, D6T-44L-06, VS351) and five Low (HTPA16x16d, HTPA32x32d, PAF9701C1, Terabee, D6T-32L-01A) [S1].
- On adjusted totals `OURS` ranks first at 4.91, then COMP-melexis-mlx90642 at 4.50, COMP-panasonic-grid-eye-amg8833 at 4.49 and COMP-milesight-vs351 at 4.31 [S2]. `OURS` is Low evidence (a target), so its raw 7.02 drops to 4.91 [S2] [A1]. The leader does not change with raw totals (7.02 against 5.29), with the Embedded weight profile (5.10 against 5.01 for Grid-EYE) or with the Grid-EYE noise score set to neutral 5 [S2] [A6]. Places 2 and 3 are a statistical tie (0.01 apart) and flip with small input changes; with Grid-EYE noise at neutral 5, MLX90642 is second at 4.50 and Grid-EYE falls to 3.98 [A6].
- `OURS` leads for one reason: the on-sensor answers criterion, weight 0.25, where every component competitor scores 1 and `OURS` 8 [S2]. Without that criterion and re-weighting the rest, `OURS` (6.69) is level with Grid-EYE (6.72) [A2].
- Datasheet corrections moved the picture: Grid-EYE now has a published NETD (typ 0.16 K at 10 frames/s on the 4 centre pixels, BM-22) and leads noise, which the frozen documents treated as unpublished; MLX90640 and MLX90642 accuracy and noise were restated from best-case headlines to table values (BM-07, BM-10, BM-28, BM-29); MLX90642 power is 92.4 mW typ (BM-25) [S3].
- No sensor die or array vendor documents a presence, count or alarm output. Panasonic, Melexis, Heimann and Omron parts output temperatures [S1] [S3]. The Grid-EYE package has an INT terminal whose function the datasheet does not describe [S1]. The only on-device counter is a finished node, COMP-milesight-vs351, with PIR presence and a detection rate of up to 95% (multiple people) and up to 99% (single person) (BM-13, BM-31), not a component [S1] [S3].
- No competitor documents a result-only mode. The VS351 exposes counts over LoRaWAN and lists no frame-readout interface, so it is result-only de facto, but its datasheet never states a mode [S1] [S4].
- Volume prices: Grid-EYE AMG8833 about $18.43 at 1000 units (BM-04) and MLX90640 $28.40 at 100 (BM-09) [S3]. These are distributor listings above the MRD's USD 2 to 15 package range and the USD 12 module ASP [S1] [A3].

## Positioning

Generated with `scorecard.py quadrant --x "On-sensor answers" --y "Power"` (score divided by 10) [S2]. All component sensors sit at the same low x position; only `OURS` and the VS351 node move right [S2].

```mermaid
quadrantChart
    title Thermal array positioning
    x-axis Low on-sensor answers --> High on-sensor answers
    y-axis Low power --> High power
    quadrant-1 Strong on both
    quadrant-2 Power only
    quadrant-3 Weak on both
    quadrant-4 On-sensor answers only
    COMP-panasonic-grid-eye-amg8833: [0.10, 0.89]
    COMP-heimann-sensor-htpa8x8d: [0.10, 1.00]
    COMP-melexis-mlx90640: [0.10, 0.20]
    COMP-melexis-mlx90642: [0.10, 0.14]
    COMP-omron-d6t-44l-06: [0.10, 0.53]
    COMP-eps-global-paf9701c1: [0.10, 0.80]
    COMP-milesight-vs351: [0.60, 0.50]
    OURS: [0.80, 0.90]
```

## Threats

| Threat | Competitor | Evidence | Why it matters |
| --- | --- | --- | --- |
| Better noise and accuracy at larger arrays, now High confidence | COMP-melexis-mlx90642 | NETD table average 0.08 K at 2 Hz, restated 0.179 K at 10 frames/s (BM-10; the 65 mK headline is a best case), pixel accuracy 1.5 °C (BM-29), against `OURS` 0.25 K (BM-17) and 2.5 °C (BM-16) [S3] | Datasheet evidence earns no confidence discount (multiplier 1.00); scores 8.9 vs `OURS` 6.4 on noise and 6.7 vs 4 on accuracy; its weaknesses are power, 92.4 mW typ (BM-25), and no on-sensor answers [S2] |
| Noise and sleep of the reference sensor | COMP-panasonic-grid-eye-amg8833 | NETD typ 0.16 K at 10 frames/s on the 4 centre pixels (BM-22) against `OURS` 0.25 K (BM-17); sleep 0.2 mA typ, 0.66 mW at 3.3 V (BM-24) [S3] | Grid-EYE, the host-compatibility reference, is quieter than the `OURS` target (10 vs 6.4 on noise); centre-pixel figure is a best case, so the lead is probably overstated [S2] [A5] |
| Accuracy of the reference sensor | COMP-panasonic-grid-eye-amg8833 | typical ±2.5 °C, no stated conditions (BM-02) against `OURS` production limit ±2.5 °C over 0 to 80 °C (BM-16, WL-16) [S3] | Not parity: a typical value and a limit are different claims, so LIR cannot say it matches Grid-EYE accuracy without a measured comparison; MR-014 asks only that LIR not degrade accuracy for a Grid-EYE host; accuracy score 4 vs 4 on the formula [S2] |
| Price anchor | COMP-panasonic-grid-eye-amg8833 | $18.43 at 1000 (BM-04) against USD 12 target (BM-21) [S3] | Cost score 6.5 vs `OURS` 7 is parity only, and the ASP is a target [S2] [A3] |
| Counting delivered as a product | COMP-milesight-vs351 | PIR presence and on-device count, detection rate up to 95% multiple, up to 99% single (BM-13, BM-31), result-only de facto [S3] | An OEM can buy a finished counter; it ranks 4th at 4.31 after rating moved to Medium; LIR must beat it on integration and price [S1] [S2] |
| Readout speed and ecosystem | COMP-melexis-mlx90640, COMP-eps-global-paf9701c1 | 0.5 to 64 Hz, open library; 360 Hz report rate [S1] | Gaps of 2 and 3 points on frame rate and openness [S2] |

## KPI gaps vs OURS

Score gaps from `scorecard.py gaps` (OURS minus the best competitor; Lead or Gap at one point or more) [S2]:

| Criterion | Weight | OURS | Best competitor | Best score | Gap | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| On-sensor answers (presence, count, alarm) | 0.25 | 8 | COMP-milesight-vs351 | 6 | +2 | Lead |
| Temperature accuracy | 0.12 | 4 | COMP-eps-global-paf9701c1 (seller claim) | 10 | -6 | Gap (MVP scale) |
| Noise (NETD at 10 frames/s) | 0.12 | 6.4 | COMP-panasonic-grid-eye-amg8833 | 10 | -3.6 | Gap (MVP scale) |
| Frame rate and readout | 0.10 | 7 | COMP-eps-global-paf9701c1 | 9 | -2 | Gap |
| Power | 0.12 | 9 | COMP-heimann-sensor-htpa8x8d | 10 | -1 | Gap (MVP scale) |
| Privacy (result-only mode) | 0.06 | 8 | COMP-milesight-vs351 (result-only de facto, rubric 5) | 5 | +3 | Lead (rubric) |
| Host integration | 0.08 | 7 | COMP-panasonic-grid-eye-amg8833 | 8 | -1 | Gap |
| Cost and availability | 0.10 | 7 | COMP-panasonic-grid-eye-amg8833 | 6.5 | +0.5 | Parity |
| Openness and ecosystem | 0.05 | 5 | COMP-melexis-mlx90640 | 8 | -3 | Gap |

Against the best datasheet-backed competitor (COMP-melexis-mlx90640 and COMP-melexis-mlx90642, 6.7) the accuracy gap is -2.7; the -6 above is against the unconditioned PAF9701C1 seller claim [S2] [A4].

KPI values behind the scores:

| KPI | OURS target | Best competitor | Best value | Basis |
| --- | --- | --- | --- | --- |
| Presence detection rate, seated person at 3 m | >=95% [S3] | COMP-milesight-vs351 (finished node, PIR-assisted, different scenario) | up to 99% (single person) | WL-01, BM-14, BM-31 |
| People count exact rate, 0 to 5 people | >=90% [S3] | COMP-milesight-vs351 (detection rate, different scenario) | up to 95% (multiple people) | WL-03, BM-13, BM-15 |
| Temperature accuracy | ±2.5 °C limit over 0 to 80 °C, production [S3] | COMP-melexis-mlx90640, COMP-melexis-mlx90642 (pixel, zone 1, isothermal) | ±1.5 °C | WL-16, BM-16, BM-28, BM-29 |
| NETD at 10 frames/s | 0.25 K [S3] | COMP-panasonic-grid-eye-amg8833 (typ, centre 4 pixels); COMP-melexis-mlx90642 (all-pixel average, restated) | 0.16 K; 0.179 K [A5] | WL-06, BM-17, BM-22, BM-10 |
| Power | 5 mW, sensor die excluded [S3] | COMP-heimann-sensor-htpa8x8d (derived, incl. sensor) | 13 mW [A5] | WL-10, BM-19, BM-06 |
| Sleep power | 20 µW, state kept [S3] | COMP-melexis-mlx90642 (frame lost, retention not stated); COMP-panasonic-grid-eye-amg8833 | 6.6 µW typ; 0.66 mW typ | WL-11, BM-20, BM-26, BM-24 |
| Module price | USD 12 ASP target [S3] | COMP-panasonic-grid-eye-amg8833 (1000 units) | $18.43 | BM-21, BM-04 |

The MLX90642 sleep figure is lower than the `OURS` target, so sleep power is not a differentiator; the two are not like for like because `OURS` keeps state in sleep and competitor retention is not stated [S3].

### Deliberate MVP scaling

| Gap | Why it is deliberate | Normalised comparison |
| --- | --- | --- |
| Temperature accuracy (-6) | the pilot (WL-05, ±3 °C) has no front end or ADC; accuracy comes from the external sensor and ADC (MRD MVP scope) [S2] | n/a: judged on the production target WL-16, a ±2.5 °C limit, against ±1.5 °C pixel accuracy for Melexis (BM-28, BM-29) and a typical ±2.5 °C for Grid-EYE (BM-02) [S3] |
| Noise (-3.6) | no front end on the pilot die (WL-06 note) [S2] | n/a: production 0.25 K target against 0.16 K typ for Grid-EYE (centre pixels, BM-22) and 0.179 K for MLX90642 (BM-10) [S3] [A5] |
| Power (-1) | pilot has no front end or ADC [S2] | production 5 mW against 13 mW derived for HTPA8x8d [S3] [A5] |

The accuracy and noise gaps are also real production gaps against the best competitor figures: the production accuracy target (WL-16) is a limit equal to the Grid-EYE typical value and behind the Melexis pixel accuracy, and the noise target (WL-06) was set from the job, not from competitors, and trails Grid-EYE and MLX90642 [S3].

## Recommended positioning

Position LIR as the first thermal-array component that answers presence, count and overheat on the sensor over I2C, so the host never runs thermal analytics or sees a frame unless it asks. Do not claim accuracy or noise leadership, and do not say "parity with Grid-EYE" for accuracy: Grid-EYE publishes a typical ±2.5 °C, Melexis publishes ±1.5 °C pixel accuracy, and noise trails Grid-EYE (0.16 K typ) and MLX90642 (0.179 K) [S2] [S3]. The lead on answers does not survive unless S3 confirms the WL-01 and WL-03 detection and count rates on a recorded test set: the VS351 already publishes detection rates of up to 95% and up to 99%, `OURS` stays Low evidence until then, and the lead is over components, not over that finished node [A1] [S3].

## Differentiators for the MRD

Copy these into `## Differentiators` in `docs/product-research/concept/mrd.md` (product manager). Scorecard leads are marked; non-scorecard axes are labelled as such [A2].

- **On-sensor answers (scorecard lead).** `OURS` leads COMP-milesight-vs351 by 2 points and every sensor component by 7 points on presence, count and alarm output (scorecard; evidence BM-13, BM-31, COMP-panasonic-grid-eye-amg8833, COMP-melexis-mlx90640, COMP-melexis-mlx90642, COMP-heimann-sensor-htpa8x8d, MR-001, MR-002, MR-004, WL-01, WL-03, WL-07) [S1] [S2]. It survives the evidence discount: `OURS` stays first at 4.91 against 4.50 [S2]. Caveats: no component datasheet read documents a presence or count output, but Grid-EYE's INT terminal is undocumented, and the VS351 is a finished node with PIR presence [S1].
- **Result-only mode in a component (scorecard lead on the rubric, thin evidence; weaker than the frozen wording).** `OURS` scores 8 against 5 for COMP-milesight-vs351 and 0 for every sensor component, a lead of 3 points (scorecard; evidence MR-007, COMP-milesight-vs351, BM-13) [S1] [S2]. The VS351 is result-only de facto: counts over LoRaWAN and no frame-readout interface, although its datasheet never states a mode [S1] [S4]. The lead is therefore a rubric artefact and exists only against sensor components, none of which documents a mode that keeps frames inside the part; against the VS351 it is closer to parity, and if the VS351 were scored 10 as result-only de facto, `OURS` would trail it by 2 on this criterion (OURS stays first overall) [S2] [A7]. The MRD should word it as "a result-only I2C component", not "no competitor has a result-only mode".
- **Open, auditable pipeline (non-scorecard axis: openness).** No competitor publishes its on-sensor or host-side presence or counting logic; the VS351 is closed and the sensors output temperatures only (evidence COMP-milesight-vs351, `competitors.md` Gaps and conflicts, MRD differentiator 3 with Tiny Tapeout Apache-2.0 templates) [S1]. Openness scores 5 for `OURS` against 8 for COMP-melexis-mlx90640 today, because the ecosystem is not built yet [S2].
- **Cost point under the 8x8 reference (non-scorecard axis: price and supply).** A USD 12 module ASP target (BM-21) sits below Grid-EYE at $18.43 per unit at 1000 (BM-04) and well below MLX90640 at $28.40 at 100 (BM-09) [S3]. The cost score is 7 against 6.5, parity within the band, so this is a hypothesis for the business case, not a scorecard lead [S2] [A3].

Competitive risks for the program manager: (1) Grid-EYE noise and MLX90642 accuracy and noise beat the `OURS` targets on datasheet evidence (COMP-panasonic-grid-eye-amg8833, COMP-melexis-mlx90642); (2) "parity with Grid-EYE" wording is unsupported (BM-02 is typical, BM-16 is a limit); (3) the VS351 already publishes detection rates (BM-13, BM-31), so WL-01 and WL-03 targets need a recorded test set; (4) Grid-EYE INT pin function unknown (RISK-017 item); (5) several datasheets are third-party hosted or older than about 18 months (Heimann 2016, MLX90640 2018, D6T 2013) [S1] [S3].

## Sources

- [S1] `docs/product-research/competition/competitors.md` (Competitor table, Gaps and conflicts)
- [S2] `docs/product-research/competition/scorecard.md` (Scorecard table, Weighted totals, gap table)
- [S3] `docs/product-research/competition/benchmarks.md` (Benchmark table, `OURS` target rows)
- [S4] `docs/research/datasheet-verification-2026-12-15.md` (verification of seven vendor datasheets read on 2026-12-15)

## Assumptions

- [A1] `OURS` carries Low evidence confidence (multiplier 0.70) until an S4 performance model or silicon backs the `WL-` targets.
- [A2] Criterion weights are the scorecard's project-profile weights, fixed from the MRD before scoring (scorecard [A2]); removing the on-sensor answers criterion lowers `OURS` raw total by 2.00 (0.25 x 8) and Grid-EYE by 0.25 (0.25 x 1); re-weighting the other 0.75 gives about 6.69 for `OURS` (5.02 / 0.75) and 6.72 for Grid-EYE (5.04 / 0.75).
- [A3] Distributor prices are indicative; the USD 12 ASP is the MRD's target (market sizing [A3]) and not a measured cost.
- [A4] The accuracy gap against the datasheet-backed competitors is 4 minus 6.7 = -2.7 points, using the scorecard's accuracy scores [S2].
- [A5] NETD at 10 frames/s is restated first order from the vendor frame rate as NETD x sqrt(10 Hz / vendor frame rate) (benchmarks.md [A3]); Grid-EYE is a centre-pixel typical value and the Melexis values are all-pixel averages (benchmarks.md [A7]). Competitor power is 3.3 V times supply current, includes the sensor die and is not like for like with WL-10 (benchmarks.md [A2]).
- [A6] Sensitivity runs of `scorecard.py totals` on a scratch copy with only the stated cell changed: Grid-EYE noise 10 replaced by the neutral 5 gives OURS 4.91, COMP-melexis-mlx90642 4.50, COMP-milesight-vs351 4.31, COMP-heimann-sensor-htpa8x8d 3.99, COMP-panasonic-grid-eye-amg8833 3.98; multipliers all 1.00 give OURS 7.02 then Grid-EYE 5.29 and VS351 5.07.
- [A7] VS351 privacy scored 10 instead of 5 on a scratch copy: VS351 raw 5.37, adjusted 4.56, ranked 2nd; OURS stays first at 4.91.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | competitive-analyst | First draft: landscape, gaps, risks, four proposed differentiators |
| 0.2 | 2026-12-15 | competitive-analyst | As-of date 2026-12-15 added to the header line |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
| 1.1 | 2026-12-15 | competitive-analyst | Accuracy text and gap rows updated to production target WL-16; totals refreshed from scorecard |
| 2.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
| 2.1 | 2026-12-15 | competitive-analyst | ECO-001, from `docs/research/datasheet-verification-2026-12-15.md`: totals, ranking, gaps and threats recomputed from the revised scorecard; "parity with Grid-EYE" removed; differentiator 2 reworded (VS351 result-only de facto); competitive risks added |
