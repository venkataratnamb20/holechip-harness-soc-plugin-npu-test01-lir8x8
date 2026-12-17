# ADR-0006: ECO-001 competitor corrections from vendor datasheets

- Status: Accepted
- Date: 2026-12-15
- Deciders: chief-architect (comparison text and rationale only; no scope, cost, schedule or LIR target change); ECO-001 opened with the user's approval on 2026-12-15
- Stage: S4 (change to G2-frozen S2 and S3 documents)
- Related: ECO-001, REQ-PERF-008, REQ-PERF-009, REQ-PKG-001, REQ-IF-009, REQ-REL-001, REQ-PWR-002, SPEC-008, SPEC-009, SPEC-019, SPEC-028, SPEC-033, SPEC-038, COMP-panasonic-grid-eye-amg8833, COMP-melexis-mlx90640, COMP-melexis-mlx90642, COMP-omron-d6t-44l-06, COMP-milesight-vs351, RISK-014, RISK-016, RISK-017, RISK-020, ADR-0002

## Context

G2 froze `docs/product-research/**` on 2026-12-15 with every competitor row at Medium or Low confidence, because the vendor datasheets could not be read at S2 [S2]. Seven vendor PDFs were downloaded and read on 2026-12-15 [S1]. They contradict several frozen figures and statements:

- The Grid-EYE AMG8833 publishes NETD typ 0.16 K at 10 frames/s on its 4 centre pixels [S1]; the frozen files said "not published", and the spec sheet called LIR's 0.25 K target "measurement parity" [S3].
- Grid-EYE accuracy ±2.5 °C is a typical value with no stated conditions, not a limit [S1]; SPEC-008 called the LIR ±2.5 °C limit "parity".
- MLX90640 and MLX90642 pixel accuracy is ±1.5 °C in zone 1 (frame ±1 °C plus non-uniformity) [S1]; the MLX90642 NETD table average is 0.08 K at 2 Hz, 0.179 K restated to 10 frames/s, not the 65 mK headline [S1].
- Omron D6T-44L-06 accuracy is ±1.5 °C max at three of its four stated points [S1].
- MLX90642 sleeps at 2 µA typ, 6.6 µW at 3.3 V, below the LIR 20 µW sleep target, which keeps state [S1].
- The VS351 datasheet gives detection rates of up to 95% (multiple people) and up to 99% (single person), uses PIR for presence, and lists no frame-readout interface [S1].
- The Grid-EYE datasheet confirms addresses 0x68 (AD_SELECT to GND) and 0x69 (AD_SELECT to VDD) and the 0.25 °C LSB, but gives no register map; its ambient range is 0 to 80 °C in high gain and −20 to 80 °C in low gain, and it draws both 4.3 mm and 5.3 mm heights [S1].

Frozen files that state a wrong competitor figure mislead G3 and any external claim. Changing them needs an ECO; CLAUDE.md asks for an ADR recording why a frozen number changed.

## Options

| Option | Summary | For | Against | Evidence |
| --- | --- | --- | --- | --- |
| A (chosen) | Correct competitor rows, scores and comparison text, and rationale wording in the PRD, SRS, interface spec and spec sheet; leave every LIR target unchanged | Frozen files match the vendor datasheets; no requirement, budget or trace link moves; the scope stays the user's | LIR's noise and accuracy targets now visibly trail the best competitors | [S1], [S4] |
| B | Option A plus tightening LIR targets (NETD to at most 0.16 K, accuracy limit to ±1.5 °C, sleep below 6.6 µW) | Restores a measurement claim | Changes `Must` and `Should` requirements, the budget and the front-end feasibility basis (RISK-001) without a front-end study; a scope change that needs the user's decision | [S1], RISK-001 |
| C (do nothing) | Leave the frozen files as they are and keep the note in `docs/research/` | No churn | The spec sheet keeps a false "parity" claim and wrong competitor values; reviewers at G3 would read them as approved | [S1] |

## Decision

Option A. The deciding criteria are evidence correctness in frozen documents and no unapproved scope change. Target changes are listed as recommendations for the user instead (Consequences).

Result after the competitive analyst's rescore with the frozen formulas: `OURS` stays first at an adjusted total of 4.91, ahead of COMP-melexis-mlx90642 at 4.50, COMP-panasonic-grid-eye-amg8833 at 4.49 and COMP-milesight-vs351 at 4.31 [S4]. No LIR target value, unit, `REQ-` ID or `SPEC-` ID changed.

Files changed under ECO-001: `competition/competitors.md`, `benchmarks.md`, `scorecard.md`, `competitive-brief.md` (competitive analyst); `concept/mrd.md`, `business-case.md` (product manager); `requirements/target-spec-sheet.md`, `interfaces.md`, `srs.md`, `prd.md` (this ADR's author); `traceability.md` regenerated. Outside the frozen tree: ADR-0002 revision note and the risk register.

## Consequences

- Positive:
  - No document claims parity with Grid-EYE on accuracy or noise; SPEC-008, SPEC-009 and SPEC-028 state where LIR trails.
  - ADR-0002 [A2] is half closed: 0x68 and 0x69 and the 0.25 °C LSB are confirmed [S1].
  - MLX90642 rows now carry High confidence, which makes the comparison firmer [S4].
- Negative and accepted trade-offs:
  - The positioning rests on on-sensor answers alone; measurement is no longer a selling point (RISK-013, RISK-014, RISK-020).
  - Differentiator 2 (result-only mode) holds only against sensor components, since the VS351 node exposes no frame (RISK-016).
- Follow-ups:
  - RISK-017 narrowed to the Grid-EYE 12-bit width, register 0x80, byte order, INT function and package height, plus the rows not yet re-read.
  - Recommendations for the user, not applied: (1) decide whether REQ-PERF-009 (NETD at most 0.25 K) should tighten towards 0.16 K, after the front-end feasibility study; (2) decide whether REQ-PERF-008 (±2.5 °C limit) should tighten towards ±1.5 °C at stated conditions; (3) confirm the reference height and relax REQ-PKG-001 from 4.3 mm to 5.3 mm if 5.3 mm is the real outline; (4) decide whether REQ-REL-001's 85 °C top, above Grid-EYE's 80 °C, is worth the 85 °C sleep-leakage exposure of RISK-019.
- How to revisit: the Panasonic reference specification, a current HTPA8x8d or MLX90640 datasheet, or the VS351 product page contradicts a corrected value; or the user accepts one of the recommendations above, which then needs its own ADR and an ECO.

## Assumptions

- [A1] The datasheet values are those extracted in the verification note [S1]; three of the seven PDFs were read by sub-readers and spot-checked only, as that note states.

## Sources

- [S1] `docs/research/datasheet-verification-2026-12-15.md`, read 2026-12-15: verification of seven vendor datasheets (Panasonic AMG88xx, Heimann HTPA8x8d, Melexis MLX90640, MLX90641 and MLX90642, Omron D6T, Milesight VS351) with page numbers and URLs.
- [S2] `docs/product-research/competition/competitors.md` (LIR-PR-COMPETITORS), G2 version: no competitor row above Medium confidence.
- [S3] `docs/product-research/requirements/target-spec-sheet.md` (LIR-PR-TARGET-SPEC-SHEET), G2 version: "measurement parity with the 8x8 reference" feature and SPEC-008 "parity" condition.
- [S4] `docs/product-research/competition/scorecard.md` and `competitive-brief.md` (LIR-PR-SCORECARD, LIR-PR-COMPETITIVE-BRIEF), ECO-001 revision read 2026-12-15: rescored totals, gaps and competitive risks.
