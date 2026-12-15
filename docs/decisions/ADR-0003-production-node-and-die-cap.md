# ADR-0003: Production node class and die-area cap

- Status: Accepted
- Date: 2026-12-15
- Deciders: the user (die cap, approved 2026-12-15 [A3]); chief-architect (node class and front-end block list; proposed a 6 mm² cap)
- Stage: S3
- Related: REQ-PROC-005, REQ-AREA-003, REQ-MEM-005, REQ-PKG-001, REQ-PKG-003, REQ-PWR-001, RISK-001, RISK-012, RISK-015

## Context

REQ-PROC-005 requires a commercial mixed-signal node with an on-chip front end and ADC, and an ADR naming the node and the front-end block list [S1]. S1 costed a 180 nm-class mixed-signal node: USD 250 K mask set, front-end and 16-bit ADC IP, and OTP IP for calibration [S2]. REQ-AREA-003 started at 4 mm² (requirements-engineer guess, SRS A7) [S1].

The S3 budget sizes the die at the GF180MCU reference node. A core of 2.36 mm² plus 350 µm IO cells gives a core-limited edge of 2.236 mm, a die of 5.0 mm² [S3]. At 4 mm² the area tree does not close. The LIR ASIC is about USD 1 of the USD 7 module cost [S2].

## Options

| Option | Summary | For | Against | Evidence |
| --- | --- | --- | --- | --- |
| A | 180 nm-class node, die cap 6 mm² (the chief architect's proposal) | Closes the budget with 15% margin over the 5.0 mm² estimate | Little room for growth of the undesigned analog blocks. Rejected by the user in favour of B | [S3] |
| B | 180 nm-class node, die cap 4 mm × 4 mm = 16 mm² | 8.6 mm² of reserve after the 15% margin; analog estimates can grow threefold before the cap binds | A die that really grew to the cap would cost about three times as much as a 5 mm² die and must be re-checked against REQ-PKG-003 and the module outline of REQ-PKG-001 | [S1][S2][S3] |
| C | Same node class, keep 4 mm² and force the fit | Keeps the SRS guess | About 1 mm² of cuts in Low-confidence analog estimates before any analog design. Rejected | [S3] |
| D | 130 or 110 nm mixed-signal node | Smaller digital area | Analog and IO barely shrink; higher mask cost not in the NRE model. Rejected | judgement |
| E (do nothing) | Leave node and cap open | — | REQ-PROC-005 asks for this ADR; the area tree cannot be anchored. Rejected | [S1] |

## Decision

Option B [A3]. Production targets a 180 nm-class mixed-signal process [S2] with 3.3 V devices (REQ-PWR-006 [S1]) and an OTP option; candidate foundry processes are quoted in the deferred commercial track. The GF180MCU open PDK is the reference node for area estimates (Low confidence). The user set the production die cap to 4 mm × 4 mm = 16 mm² on 2026-12-15. The 5.0 mm² estimate stays the planning value. The deciding criterion (user) is ample room for the undesigned analog front end and later features.

Front-end block list for REQ-PROC-005:

- 64-channel input multiplexer (REQ-IF-008 [S1])
- chopper low-noise amplifier with programmable gain
- 16-bit ADC, sigma-delta assumed (REQ-NUM-004 [S1])
- die-temperature sensor channel
- bandgap, bias and 3.3 V to 1.8 V regulator [A4]
- power-on reset
- main and low-power oscillators
- OTP calibration store of at least 2560 bits (REQ-MEM-005 [S1])
- a TEST pad and an analog test-bus pad (ADR-0002)

## Consequences

- Positive: the `Area (production)` tree of LIR-PR-PPA-BUDGET closes at 5.0 of 13.6 mm² available [S3].
- Negative and accepted trade-offs: the cap no longer limits die cost. If the die grows towards 16 mm², dies per wafer fall about threefold against 5 mm² [A2], and REQ-PKG-003 (USD 7 module) and REQ-PKG-001 (11.6 × 8.0 mm outline holding both dies) must be re-checked (RISK-015). All analog and OTP areas are Low-confidence judgements (RISK-001). The 74-pad wire-bonded thermopile interface is an assumption while no raw-output die source exists (RISK-010).
- Follow-ups:
  - Requirements engineer: change REQ-AREA-003 from 6 mm² to 16 mm² (4 × 4 mm), keep the 5.0 mm² estimate in its rationale, and cite this ADR in REQ-PROC-005.
  - Program manager: open a risk for the unanchored analog and OTP areas.
  - Deferred track: obtain foundry PDK anchors to replace the GF180MCU numbers.
- How to revisit: a foundry quote or analog floorplan above 13.6 mm²; a die-cost analysis showing the ASIC above about USD 1 [S2]; a module outline that cannot hold a die at the cap.

## Assumptions

- [A1] GF180MCU stands in for a 180 nm-class commercial node for area only. Its IO cell height (350 µm, estimated) is on the large side, so the estimate is conservative.
- [A2] Dies per wafer scale roughly inversely with die area: 16 ÷ 5.0 ≈ 3.2.

- [A3] The user's decision of 2026-12-15, relayed by the coordinating session: die cap 4 mm × 4 mm = 16 mm².
- [A4] A 1.8 V core regulated from the 3.3 V supply, as on 180 nm-class nodes with 1.8 V core devices.

## Sources

- [S1] `docs/product-research/requirements/srs.md` (LIR-PR-SRS): REQ-PROC-005, REQ-AREA-003 and its earlier 4 mm² assumption A7, REQ-PKG-001, REQ-PKG-003.
- [S2] `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL): production on a 180 nm-class mixed-signal node, mask set USD 250 K (A20), front-end and ADC IP and OTP IP (A23), unit cost USD 7 with the LIR ASIC about USD 1 (A31).
- [S3] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET): Area (production) tree and its die-edge arithmetic.
