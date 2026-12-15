# Competitive brief: LIR 8x8 thermopile infrared array temperature-sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-COMPETITIVE-BRIEF | 2.0 | Approved | 2026-12-15 | competitive-analyst |

Project: lir · Segment: smart building and HVAC occupancy; appliance overheat (edge) · MVP scale: pilot with off-chip sensor, front end and ADC, accuracy relaxed to ±3 °C (MRD MVP scope) · As of: 2026-12-15

## Landscape

- Twelve products sell into low-resolution thermopile sensing in `competitors.md` [S1]; seven are scored with `OURS` [S2]. Every row is Medium or Low confidence, none High, because the vendor datasheets could not be read in full [S1].
- On adjusted totals `OURS` ranks first at 4.86, then COMP-melexis-mlx90642 at 4.13 and COMP-panasonic-grid-eye-amg8833 at 3.98 [S2]. `OURS` is Low evidence (a target), so its raw 6.95 drops to 4.86 [S2] [A1]. The leader does not change with raw totals or with the Embedded weight profile [S2].
- `OURS` leads for one reason: the on-sensor answers criterion, weight 0.25, where every component competitor scores 1 and `OURS` 8 [S2]. Without that criterion `OURS` is not ahead of the best sensors [S2] [A2].
- No sensor die or array vendor states a presence, count or alarm output. Panasonic, Melexis, Heimann and Omron parts output temperatures [S1] [S3]. The only on-device counter is a finished node, COMP-milesight-vs351, with an 80 to 90% doorway count claim (BM-13), not a component [S1] [S3].
- No result-only (no frame readout) mode was found on any competitor [S1]. Whether the VS351 can emit frames is not stated [S1].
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
    COMP-melexis-mlx90640: [0.10, 0.17]
    COMP-melexis-mlx90642: [0.10, 0.50]
    COMP-omron-d6t-44l-06: [0.10, 0.53]
    COMP-eps-global-paf9701c1: [0.10, 0.80]
    COMP-milesight-vs351: [0.60, 0.50]
    OURS: [0.80, 0.90]
```

## Threats

| Threat | Competitor | Evidence | Why it matters |
| --- | --- | --- | --- |
| Better noise and accuracy at larger arrays | COMP-melexis-mlx90642 | NETD 65 mK at 2 Hz, restated 0.145 K at 10 frames/s (BM-10), against `OURS` 0.25 K (BM-17); pin compatible with MLX90640 [S3] | Melexis is moving down-market and sets the interface and noise expectations; scores 10 vs `OURS` 5.8 on noise [S2] |
| Accuracy of the reference sensor | COMP-panasonic-grid-eye-amg8833 | ±2.5 °C (BM-02) against `OURS` production target ±2.5 °C over 0 to 80 °C (BM-16, WL-16) [S3] | Parity, not a lead: LIR must not degrade accuracy for a Grid-EYE host (MR-014); accuracy score 4 vs 4 [S2] |
| Price anchor | COMP-panasonic-grid-eye-amg8833 | $18.43 at 1000 (BM-04) against USD 12 target (BM-21) [S3] | Cost score 6.5 vs `OURS` 7 is parity only, and the ASP is a target [S2] [A3] |
| Counting delivered as a product | COMP-milesight-vs351 | on-device count, 80 to 90% (BM-13) [S3] | An OEM can buy a finished counter; LIR must beat it on integration and price [S1] |
| Readout speed and ecosystem | COMP-melexis-mlx90640, COMP-eps-global-paf9701c1 | 0.5 to 64 Hz, open library; 360 Hz report rate [S1] | Gaps of 2 and 3 points on frame rate and openness [S2] |

## KPI gaps vs OURS

Score gaps from `scorecard.py gaps` (OURS minus the best competitor; Lead or Gap at one point or more) [S2]:

| Criterion | Weight | OURS | Best competitor | Best score | Gap | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| On-sensor answers (presence, count, alarm) | 0.25 | 8 | COMP-milesight-vs351 | 6 | +2 | Lead |
| Temperature accuracy | 0.12 | 4 | COMP-melexis-mlx90640 | 10 | -6 | Gap (MVP scale) |
| Noise (NETD at 10 frames/s) | 0.12 | 5.8 | COMP-melexis-mlx90642 | 10 | -4.2 | Gap (MVP scale) |
| Frame rate and readout | 0.10 | 7 | COMP-eps-global-paf9701c1 | 9 | -2 | Gap |
| Power | 0.12 | 9 | COMP-heimann-sensor-htpa8x8d | 10 | -1 | Gap (MVP scale) |
| Privacy (result-only mode) | 0.06 | 8 | COMP-milesight-vs351 (no published value) | 5 | +3 | Lead |
| Host integration | 0.08 | 7 | COMP-panasonic-grid-eye-amg8833 | 8 | -1 | Gap |
| Cost and availability | 0.10 | 7 | COMP-panasonic-grid-eye-amg8833 | 6.5 | +0.5 | Parity |
| Openness and ecosystem | 0.05 | 5 | COMP-melexis-mlx90640 | 8 | -3 | Gap |

KPI values behind the scores:

| KPI | OURS target | Best competitor | Best value | Basis |
| --- | --- | --- | --- | --- |
| Presence detection rate, seated person at 3 m | >=95% [S3] | none published | n/a | WL-01, BM-14 |
| People count exact rate, 0 to 5 people | >=90% [S3] | COMP-milesight-vs351 (doorway, different scenario) | 90% upper end of 80 to 90% | WL-03, BM-13, BM-15 |
| Temperature accuracy | ±2.5 °C over 0 to 80 °C, production [S3] | COMP-melexis-mlx90640 (typ) | about ±1 °C | WL-16, BM-16 |
| NETD at 10 frames/s | 0.25 K [S3] | COMP-melexis-mlx90642 (claim, restated) | 0.145 K [A4] | WL-06, BM-17, BM-10 |
| Power | 5 mW, sensor die excluded [S3] | COMP-heimann-sensor-htpa8x8d (derived, incl. sensor) | 13 mW [A5] | WL-10, BM-19, BM-06 |
| Sleep power | 20 µW [S3] | none published | n/a | WL-11, BM-20 |
| Module price | USD 12 ASP target [S3] | COMP-panasonic-grid-eye-amg8833 (1000 units) | $18.43 | BM-21, BM-04 |

### Deliberate MVP scaling

| Gap | Why it is deliberate | Normalised comparison |
| --- | --- | --- |
| Temperature accuracy (-6) | the pilot (WL-05, ±3 °C) has no front end or ADC; accuracy comes from the external sensor and ADC (MRD MVP scope) [S2] | n/a: judged on the production target WL-16, ±2.5 °C, parity with Grid-EYE and behind the MLX90640 typical about ±1 °C [S3] |
| Noise (-4.2) | no front end on the pilot die (WL-06 note) [S2] | n/a: production 0.25 K target against restated 0.145 K [S3] [A4] |
| Power (-1) | pilot has no front end or ADC [S2] | production 5 mW against 13 mW derived for HTPA8x8d [S3] [A5] |

The accuracy and noise gaps are also real production gaps against the best competitor figures: production accuracy (WL-16) is set at parity with Grid-EYE, and noise (WL-06) was set from the job, not from competitors [S3].

## Recommended positioning

Position LIR as the first thermal-array part that answers presence, count and overheat on the sensor over I2C, so the host never runs thermal analytics or sees a frame unless it asks. Do not claim accuracy or noise leadership: accuracy is at parity with Grid-EYE (WL-16) and trails the MLX90640 typical figure, and noise trails the MLX90642 claim [S2] [S3]. The lead on answers does not survive unless S3 confirms the WL-01 and WL-03 detection and count rates on a recorded test set, since no competitor publishes a comparable result and `OURS` stays Low evidence until then [A1].

## Differentiators for the MRD

Copy these into `## Differentiators` in `docs/product-research/concept/mrd.md` (product manager). Scorecard leads are marked; non-scorecard axes are labelled as such [A2].

- **On-sensor answers (scorecard lead).** `OURS` leads COMP-milesight-vs351 by 2 points and every sensor component by 7 points on presence, count and alarm output (scorecard; evidence BM-13, COMP-panasonic-grid-eye-amg8833, COMP-melexis-mlx90640, COMP-heimann-sensor-htpa8x8d, MR-001, MR-002, MR-004, WL-01, WL-03, WL-07) [S1] [S2]. It survives the evidence discount: `OURS` stays first at 4.86 against 4.13 [S2].
- **Result-only privacy mode (scorecard lead, thin evidence).** `OURS` leads by 3 points because no competitor documents a mode that keeps frames inside the part (scorecard; evidence MR-007, COMP-milesight-vs351 frame readout not stated) [S1] [S2]. The best competitor score is 5 on an unpublished value, so S3 should confirm by searching for datasheets before the claim is external.
- **Open, auditable pipeline (non-scorecard axis: openness).** No competitor publishes its on-sensor or host-side presence or counting logic; the VS351 is closed and the sensors output temperatures only (evidence COMP-milesight-vs351, `competitors.md` Gaps and conflicts, MRD differentiator 3 with Tiny Tapeout Apache-2.0 templates) [S1]. Openness scores 5 for `OURS` against 8 for COMP-melexis-mlx90640 today, because the ecosystem is not built yet [S2].
- **Cost point under the 8x8 reference (non-scorecard axis: price and supply).** A USD 12 module ASP target (BM-21) sits below Grid-EYE at $18.43 per unit at 1000 (BM-04) and well below MLX90640 at $28.40 at 100 (BM-09) [S3]. The cost score is 7 against 6.5, parity within the band, so this is a hypothesis for the business case, not a scorecard lead [S2] [A3].

## Sources

- [S1] `docs/product-research/competition/competitors.md` (Competitor table, Gaps and conflicts)
- [S2] `docs/product-research/competition/scorecard.md` (Scorecard table, Weighted totals, gap table)
- [S3] `docs/product-research/competition/benchmarks.md` (Benchmark table, `OURS` target rows)

## Assumptions

- [A1] `OURS` carries Low evidence confidence (multiplier 0.70) until an S4 performance model or silicon backs the `WL-` targets.
- [A2] Criterion weights are the scorecard's project-profile weights, fixed from the MRD before scoring (scorecard [A2]); removing the on-sensor answers criterion lowers `OURS` raw total by 1.75 (0.25 x 7) before re-weighting.
- [A3] Distributor prices are indicative; the USD 12 ASP is the MRD's target (market sizing [A3]) and not a measured cost.
- [A4] NETD at 10 frames/s is restated first order from the vendor frame rate as NETD x sqrt(10 Hz / vendor frame rate) (benchmarks.md [A3]).
- [A5] Competitor power is 3.3 V times supply current, includes the sensor die and is not like for like with WL-10 (benchmarks.md [A2]).

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | competitive-analyst | First draft: landscape, gaps, risks, four proposed differentiators |
| 0.2 | 2026-12-15 | competitive-analyst | As-of date 2026-12-15 added to the header line |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
| 1.1 | 2026-12-15 | competitive-analyst | Accuracy text and gap rows updated to production target WL-16; totals refreshed from scorecard |
| 2.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
