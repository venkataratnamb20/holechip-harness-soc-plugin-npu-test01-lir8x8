# Risk register: lir

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PRG-RISK-REGISTER | 2.0 | Approved | 2026-12-15 | program-manager |

Created 2026-12-14 by `/npu:init`. Owned by `program-manager`. Updated at every gate and whenever a risk is found, changes or closes.

## Scales

Likelihood and Impact are ordinal ratings from 1 to 5 [A1] on the scales below, not measured quantities. Score = Likelihood × Impact.

| Rating | Likelihood | Impact |
| --- | --- | --- |
| 1 | Rare: not expected in this program | Negligible: absorbed inside one sub-stage |
| 2 | Unlikely: could happen, no sign yet | Minor: slips one sub-stage or one non-key target |
| 3 | Possible: has happened on similar programs | Moderate: slips a gate or misses a `Should` requirement |
| 4 | Likely: early signs are present | Major: misses a `Must` requirement or a shuttle date |
| 5 | Almost certain: already happening | Severe: respin, program stop, or legal exposure |

Bands [A1]: score 15 to 25 High, 8 to 12 Medium, 1 to 6 Low. Review High risks at every gate.

## Risks

| ID | Risk | Likelihood | Impact | Owner | Mitigation | Trigger | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| RISK-001 | Because the open Sky130 PDK has no front end or ADC on the pilot die, the pilot cannot prove production accuracy, noise or power, and the production WL-16 accuracy of ±2.5 °C [S8] depends on a front end that is not yet designed [S2][S7], so the pilot proves the flow but not product competitiveness | 4 | 4 | chief-architect | Keep pilot and production targets apart in the spec sheet; size the pilot to the shuttle; S3 front-end feasibility study for WL-16 [S8] before any production target is set; hold production numbers for the deferred commercial track | A production target is set from pilot-node data, or the S3 feasibility study cannot reach ±2.5 °C [S8] | Open |
| RISK-002 | PDK rules, foundry data or other NDA material leaks into prompts, web requests, commits or docs | 2 | 5 | cad-engineer | Keep PDK installs outside the repository; `.gitignore` NDA patterns; no web or external tool calls on NDA paths | Any NDA file appears in `git status` or a prompt | Open |
| RISK-003 | Invented or unsourced numbers enter the market, competitor or spec documents and drive wrong requirements; S1 and S2 still carry unsourced inputs (see RISK-009, RISK-011 and RISK-015) | 3 | 4 | program-manager | Evidence tags on every number; confidence on competitor and spec rows; independent gate reviews; `npu-trace evidence docs/product-research` before G1 | A reviewer spot check or `npu-trace evidence` finds an untagged number | Open |
| RISK-004 | Because the TTSKY27a deadline is only given as May 2027 with no fixed day [S2] and the pilot GDS-ready date is assumed to be 2027-04-30 [S2], a slip or a changed run date could miss the run; the dates are estimates that may change [S2] | 3 | 4 | program-manager | Record the deadline with its source in the NRE model [S2]; keep TTSKY27b (September 2027) and chipIgnite CI2705 (commitment 2027-03-20, tapeout 2027-05-19) as costed backups [S2]; re-read the Tiny Tapeout runs page before G2 and before submission | The runs page shows a fixed TTSKY27a day earlier than 2027-04-30 [S2], or the GDS-ready forecast passes that date [S2] | Mitigating |
| RISK-005 | Competitor data goes stale during the program, so the scorecard and differentiators drift | 3 | 3 | competitive-analyst | Date every source; refresh S2 with `/npu:compete --refresh` before G2; Melexis is moving down-market [S5], so re-check its parts first | A tracked competitor announces a new product | Open |
| RISK-006 | Young open EDA tools or MCP servers break or change, stalling later stages | 3 | 3 | cad-engineer | Pin the container tag in the toolchain lock and an ADR; keep third-party servers optional | `npu-state doctor` reports a version change | Open |
| RISK-007 | Because the 3x2 tile block is 81.26% full at 60% utilisation with 0.0129 mm2 of headroom [S2] and the cell areas are recalled rather than re-read [S2], the digital design may outgrow 3 x 2 tiles in S3 | 4 | 2 | chief-architect | Size the tile from the PPA budget in S3; the fallback 4x2 block of 8 tiles is costed at about EUR 140 more [S2] and USD 218.54 K total against USD 218.35 K [S2]; keep the fit plan and an ADR; the business case needs the pilot within 4x2 at G2 [S3] | S3 PPA budget exceeds the 3x2 area of 0.1149 mm2 [S2] | Mitigating |
| RISK-008 | The thermopile array (64 pixels [A2]) is MEMS that Sky130 cannot make and the Tiny Tapeout analog path is limited to 500 ohm, 5 pF and 4 mA [S2]; the MRD adopts a pilot with sensor, front end, ADC and flash off-chip [S7], so the residual risk is that the pilot gives no evidence on NETD or front-end power (WL-06, WL-10) [S8] | 2 | 4 | chief-architect | Pilot defined as the digital readout, calibration and interface SoC with an external sensor and ADC [S7][S3]; record the split in an ADR; keep the production front end for the deferred track; die source tracked in RISK-010 | The pilot spec requires an on-chip sensor or analog front end, or the shuttle analog terms [A3] change | Mitigating |
| RISK-009 | Because the building attach rate of 10% and the device counts of 60 M and 150 M a year have no primary source [S1], the year-3 SOM of USD 1.35 M could fall to about half; the 5% attach case alone gives USD 918.00 K [S1] | 4 | 4 | product-manager | Verify first the room air conditioner and occupancy sensor counts, then OEM interviews on attach rate [S1]; production Go condition needs attach of at least 10% [S3]; re-run market sizing with sourced counts | OEM interviews or a sourced count put the building attach rate below 5% [S1], or a device count falls below half of 60 M [S1] | Open |
| RISK-010 | Because S2 found no raw-output thermopile die source [S5][S6] and the supplier was never surveyed [S9], the pilot carrier board and the production module may have no die to buy, which would block the pilot bring-up, production and the die-agnostic differentiator MR-012 [S7] | 4 | 5 | product-manager | Name a thermopile die or raw-output array source before G2 [S3]; ask Panasonic, Melexis, Heimann and Omron for raw-output or bare-die terms; keep MR-012 as Could [S7]; fall back to a Grid-EYE breakout read over I2C for pilot frames (costed at USD 1.00 K for samples, ADC and reference parts [S2]) | No supplier replies with raw-output or bare-die terms by G2, or the G2 condition for a named die source is unmet [S3] | Open |
| RISK-011 | Because the Tiny Tapeout FAQ sets no Sky130 ownership, resale or commercial-use terms and no tile price [S2], and the digital tile price of EUR 70 is taken from the analog page [S2], chips may not be saleable or the price may differ from the USD 218.35 K pilot budget [S2] | 3 | 4 | product-manager | Read the Tiny Tapeout calculator and ask Tiny Tapeout for the commercial-use terms before submission; business case condition: tile price within twice EUR 70 [S3]; pilot chips are engineering samples with no revenue [S2]; chipIgnite at USD 265.19 K is the alternative [S2] | The calculator shows a digital tile price above EUR 140 [S3], or the terms exclude commercial use or resale | Open |
| RISK-012 | Because the base case recovers the USD 3.68 M production NRE in 6.5 years against a five-year module life [S3][A5], production may never pay back; the low case takes 13.1 years and only the high case (3.9 years) pays back in time [S3] | 4 | 4 | product-manager | Recompute payback after attach rate, ASP and unit cost are sourced (RISK-009, RISK-015); production remains a conditional Go decided after the pilot, with payback of at most 5 years as a condition [S3]; reduce production NRE (the range is USD 3.06 M to USD 4.62 M [S2]) or raise the margin | The recomputed base-case payback stays above 5 years after the market and price inputs are sourced [S3][A5] | Open |
| RISK-013 | Because the scorecard lead rests on one criterion (on-sensor answers, weight 0.25, OURS 8 against 6 for COMP-milesight-vs351 and 1 for every sensor component) and OURS is scored from Low-confidence targets (multiplier 0.70) [S4], the lead may not survive if a competitor adds on-device answers or the targets are not met; without that criterion OURS is not ahead of the best sensors [S5] | 3 | 4 | competitive-analyst | Record a test set for WL-01 and WL-03 before any external claim (MR-015, checked at G2) [S3][S7]; keep the claim to on-sensor answers and do not claim accuracy or noise leadership [S5]; re-score after the S4 performance model | A sensor vendor or the VS351 maker announces on-device presence or count output, or the WL-01 or WL-03 test set misses its targets (95% presence, 90% count) [S5] | Open |
| RISK-014 | Because LIR trails Melexis on accuracy (score 3.3 against 10 for COMP-melexis-mlx90640, about ±1 °C typical) and noise (0.25 K against 0.145 K for COMP-melexis-mlx90642) [S4][S5], and Melexis is moving down-market [S5], OEMs may reject LIR for measurement-grade uses; the production WL-16 target of ±2.5 °C only matches Grid-EYE and depends on an undesigned front end (see RISK-001) [S8] | 4 | 4 | chief-architect | Position on answers, not accuracy or noise [S5]; S3 front-end feasibility study for WL-16 and WL-06 [S8]; chief-architect to confirm feasibility of the production front end [S8]; track MLX90642 pricing and pin compatibility | The S3 study cannot reach ±2.5 °C [S8], or MLX90642 appears at distributor prices near the USD 12 ASP [S1] | Open |
| RISK-015 | Because the USD 12 module ASP is a target and the USD 7 unit cost (range USD 5 to 9) is an unquoted estimate [S2], while distributor prices are USD 18.43 at 1000 units and USD 28.40 at 100 units [S5], margin may be smaller than USD 5 a module; at USD 9 unit cost the base payback would be about 10.9 years [A4] | 3 | 4 | product-manager | Get a partner die quote and package estimate for a unit cost of at most USD 7 (production Go condition) [S3]; OEM interviews on ASP of at least USD 12 [S3]; refresh distributor prices in S2 refresh | A die or package quote gives a unit cost above USD 7 [S2], or OEM interviews support an ASP below USD 12 [S3] | Open |
| RISK-016 | Because the privacy differentiator rests on the absence of a competitor counter-example (OURS 8, best competitor 5 on an unpublished value, sensor components 0) [S4][S5], a competitor datasheet showing a result-only mode would erase the lead | 2 | 2 | competitive-analyst | Re-search competitor datasheets for a result-only mode in S3 [S7]; keep the claim internal until confirmed [S5] | A competitor datasheet documents a result-only or counts-only mode [S5] | Open |
| RISK-017 | Because no competitor row has High confidence (vendor datasheets unreadable, HTTP 403 or binary PDFs) [S6], seven scored rows carry Medium or Low confidence and multipliers of 0.85 and 0.70 [S4], scorecard values and prices may be wrong when datasheets are read | 4 | 3 | competitive-analyst | Re-verify against the primary datasheets before G2 [S6]; upgrade rows to High where the datasheet is read in full; re-run the scorecard totals | A primary datasheet read in full contradicts a scorecard value, or the datasheet re-check is not done before G2 [S6] | Open |

## Closed risks

Move closed rows here with the date and the evidence that closed them; keep the same table header so the register still parses. A seed risk that does not apply to this project is closed here with the reason, never deleted.

RISK-001 to RISK-006 were reviewed at S0: none is NPU- or NLP-specific, automotive is off (no safety-case risk added), so none is closed. The S2 review on 2026-12-15 closed no risk: RISK-007 and RISK-008 are re-rated and now Mitigating, RISK-004 is Mitigating.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 | cad-engineer | Seeded by /npu:init; added RISK-007 (tile estimate) and RISK-008 (analog and thermopile front end on a digital open shuttle) |
| 1.0 | 2026-12-14 | auto | Approved for G0 |
| 1.1 | 2026-12-15 | program-manager | S2 refresh: added RISK-009 to RISK-017 (market attach, die supply, Tiny Tapeout terms, payback, lead concentration, Melexis gap, price anchor, privacy claim, competitor evidence quality); updated RISK-001, RISK-003, RISK-004, RISK-005; re-rated RISK-007 (3x4 to 4x2) and RISK-008 (4x5 to 2x4); removed a document-version citation from [S3] |
| 2.0 | 2026-12-15 | gate-reviewer | Approved for G1 |

## Assumptions

- [A1] The rating scales and score bands above are the npu harness convention (risk-register skill), not measured data.

- [A2] The product is an 8x8 thermopile infrared array temperature sensor, so 8x8 gives 64 pixels; taken from the product name in the project brief, not from a datasheet.
- [A3] Whether the Tiny Tapeout Sky130 shuttle offers analog pins and analog tiles, and on what terms, is unverified at S0; S1 shuttle selection checks it against current shuttle documentation.
- [A4] Derived by the program manager: payback = production NRE USD 3.68 M [S2] divided by (112.5 K modules a year [S1] times a margin of USD 3, which is ASP USD 12 [S1] less unit cost USD 9 [S2]) = 10.9 years; same method as the business case.
- [A5] A module life of about five years is the business-case yardstick (business case A2), a judgement, not a measured life.

## Sources

- [S1] `docs/product-research/concept/market-sizing.md` (LIR-PR-MARKET-SIZING): device counts 60 M and 150 M, attach 10% (A1, A2, A6, A7, none with a primary source), year-3 SOM USD 1.35 M, attach 5% case USD 918.00 K, ASP USD 12, MLX90642 and Grid-EYE price context.
- [S2] `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL): TTSKY27a submission May 2027 with no fixed day, GDS-ready 2027-04-30 (A19), TTSKY27b September 2027, chipIgnite CI2705 dates and USD 265.19 K, 3x2 fill 81.26% and headroom 0.0129 mm2, 3x2 area 0.1149 mm2, 4x2 fallback, pilot USD 218.35 K and USD 218.54 K, EUR 70 tile price (A12, unverified), FAQ without Sky130 terms (S5 there), production NRE USD 3.68 M (range USD 3.06 M to USD 4.62 M), unit cost USD 7 (A31, range USD 5 to 9), samples USD 1.00 K (A14), analog path 500 ohm, 5 pF, 4 mA.
- [S3] `docs/product-research/concept/business-case.md` (LIR-PR-BUSINESS-CASE): payback 13.1, 6.5 and 3.9 years; pilot and production Go conditions; proposed risks.
- [S4] `docs/product-research/competition/scorecard.md` (LIR-PR-SCORECARD): on-sensor answers weight 0.25, OURS 8, COMP-milesight-vs351 6, sensors 1; Low multiplier 0.70, Medium 0.85; accuracy 3.3 against 10; privacy 8 against 5.
- [S5] `docs/product-research/competition/competitive-brief.md` (LIR-PR-COMPETITIVE-BRIEF): threats, MLX90642 NETD 0.145 K against 0.25 K, distributor prices USD 18.43 at 1000 and USD 28.40 at 100, no raw-output die source, targets 95% presence and 90% count.
- [S6] `docs/product-research/competition/competitors.md` (LIR-PR-COMPETITORS): no High-confidence row; vendor pages HTTP 403 and binary PDFs; no raw-output die source.
- [S7] `docs/product-research/concept/mrd.md` (LIR-PR-MRD): MVP scope with sensor, front end, ADC and flash off-chip; MR-012 Could; MR-014, MR-015.
- [S8] `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE): WL-06 and WL-10 pilot gaps; WL-16 production accuracy ±2.5 °C (chief architect to confirm feasibility).
- [S9] `docs/product-research/concept/ideation.md` (LIR-PR-IDEATION): A3 die supplier not verified with any supplier.
