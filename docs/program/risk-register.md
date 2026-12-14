# Risk register: lir

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PRG-RISK-REGISTER | 1.0 | Approved | 2026-12-14 | program-manager |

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
| RISK-001 | The open PDK cannot reach the production performance, power and area targets, so the pilot tile proves the flow but not product competitiveness | 4 | 4 | chief-architect | Keep pilot and production targets apart in the spec sheet; size the pilot to the shuttle; hold production numbers for the deferred commercial track | A production target is set from pilot-node data | Open |
| RISK-002 | PDK rules, foundry data or other NDA material leaks into prompts, web requests, commits or docs | 2 | 5 | cad-engineer | Keep PDK installs outside the repository; `.gitignore` NDA patterns; no web or external tool calls on NDA paths | Any NDA file appears in `git status` or a prompt | Open |
| RISK-003 | Invented or unsourced numbers enter the market, competitor or spec documents and drive wrong requirements | 3 | 4 | program-manager | Evidence tags on every number; confidence on competitor and spec rows; independent gate reviews | A reviewer spot check finds an untagged number | Open |
| RISK-004 | The open shuttle chosen for the pilot closes or changes terms before the design is ready | 3 | 4 | program-manager | Record the shuttle date with its source in the NRE model; plan an alternate shuttle and PDK | Shuttle date is inside the critical path of the schedule | Open |
| RISK-005 | Competitor data goes stale during the program, so the scorecard and differentiators drift | 3 | 3 | competitive-analyst | Date every source; refresh S2 with `/npu:compete --refresh` before G2 | A tracked competitor announces a new product | Open |
| RISK-006 | Young open EDA tools or MCP servers break or change, stalling later stages | 3 | 3 | cad-engineer | Pin the container tag in the toolchain lock and an ADR; keep third-party servers optional | `npu-state doctor` reports a version change | Open |
| RISK-007 | The tile size is still an estimate, so the chosen shuttle tile count may prove too small for the digital readout, calibration and interface logic of the sensor SoC | 3 | 4 | chief-architect | Size the tile from the PPA budget in S3; keep a fit plan and an ADR; keep a larger-tile fallback in the NRE model | S3 PPA budget exceeds the area of the tile count assumed in S1 | Open |
| RISK-008 | The thermopile pixel array (8x8, 64 pixels [A2]) is a MEMS or discrete sensor that the Sky130 open shuttle cannot fabricate, and the shuttle's analog access may not suit a low-level thermopile readout; the sensor then has to be external and the analog front end off-chip or on an analog-capable tile | 4 | 5 | chief-architect | In S1 confirm with the shuttle terms [A3] what analog pins and analog tiles exist; define the pilot as the digital readout, calibration and interface SoC with an external sensor and ADC; record the split in an ADR; keep the production analog front end for the deferred track | Shuttle analog-pin or tile terms do not cover the front-end need, or the pilot spec requires an on-chip sensor | Open |

## Closed risks

Move closed rows here with the date and the evidence that closed them; keep the same table header so the register still parses. A seed risk that does not apply to this project is closed here with the reason, never deleted.

RISK-001 to RISK-006 were reviewed at S0: none is NPU- or NLP-specific, automotive is off (no safety-case risk added), so none is closed.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 | cad-engineer | Seeded by /npu:init; added RISK-007 (tile estimate) and RISK-008 (analog and thermopile front end on a digital open shuttle) |
| 1.0 | 2026-12-14 | auto | Approved for G0 |

## Assumptions

- [A1] The rating scales and score bands above are the npu harness convention (risk-register skill), not measured data.

- [A2] The product is an 8x8 thermopile infrared array temperature sensor, so 8x8 gives 64 pixels; taken from the product name in the project brief, not from a datasheet.
- [A3] Whether the Tiny Tapeout Sky130 shuttle offers analog pins and analog tiles, and on what terms, is unverified at S0; S1 shuttle selection checks it against current shuttle documentation.

## Sources

None yet. Add `[S#]` entries here for any number used in a risk, mitigation or trigger. The Tiny Tapeout analog terms are an assumption [A3] until S1 cites the shuttle page.
