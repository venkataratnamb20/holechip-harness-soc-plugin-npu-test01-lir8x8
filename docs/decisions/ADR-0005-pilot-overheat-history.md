# ADR-0005: Pilot overheat rate-of-rise on a frame-maximum history

- Status: Accepted
- Date: 2026-12-15
- Deciders: chief-architect (technical choice within the SRS; no scope, cost or schedule change)
- Stage: S3
- Related: WL-07, WL-08, REQ-PERF-010, REQ-PERF-011, REQ-MEM-001, REQ-MEM-004, RISK-007

## Context

WL-07 lists "1 history frame" for the rate-of-rise detector. At 64 × 12 bits that is 768 bits [S1]. Frame, background and history frame together come to 2304 bits, above the 2048-bit pilot cap of REQ-MEM-001 [S1]. The SRS left the choice to the chief architect (SRS section 5). The WL-07 target, an alarm within 1 s, is not in question [S1].

## Options

| Option | Summary | For | Against | Evidence |
| --- | --- | --- | --- | --- |
| A | Reuse the background store as the rate reference | No extra bits | The background adapts slowly to the empty room, so a person entering also looks like a rise; couples the presence and alarm paths. Rejected | [S2] |
| B | Keep a per-pixel history frame and raise the cap or the tile count | Same algorithm in pilot and production | 768 bits cost 15374.7 µm² of flip-flops on the pilot. Rejected for the pilot | [S2] |
| C | Rate-of-rise on a 16-entry history of the 12-bit frame maximum (192 bits) | Pixel state 1794 bits within 2048; hot-spot alarms follow the hottest pixel anyway | Rise measured on the frame maximum only, not per pixel | [S2] |

## Decision

We choose C for the pilot. The production device keeps the 768-bit per-pixel history as an option inside REQ-MEM-004 [S2]. The deciding criterion is fitting REQ-MEM-001 without coupling the presence path to the alarm path.

## Consequences

- Positive: pilot pixel state is 1794 of 2048 bits [S2], and the golden model has one pilot alarm algorithm.
- Negative and accepted trade-offs: on the pilot, WL-07's "1 history frame" becomes a 16-entry frame-maximum history. A rise in a pixel that is not the hottest is not detected by the rate path; the absolute threshold still covers it.
- Follow-ups: S4 checks WL-08 false alarms with the frame-maximum detector on the recorded set.
- How to revisit: the WL-08 analysis showing the frame-maximum detector misses the false-alarm target.

## Assumptions

- [A1] A 16-entry ring gives rate windows up to 1.6 s at 10 frames/s, covering the 1 s alarm latency of WL-07.

## Sources

- [S1] `docs/product-research/requirements/srs.md` (LIR-PR-SRS): REQ-MEM-001 (2048 bits), REQ-PERF-010, section 5 sizing (2304 bits); WL-07 via `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE).
- [S2] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET): Pixel-state storage (pilot) tree, Area (pilot) leaf of the frame store, Working storage (production) tree.
