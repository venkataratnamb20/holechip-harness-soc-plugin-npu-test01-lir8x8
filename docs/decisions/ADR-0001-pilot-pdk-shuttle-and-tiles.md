# ADR-0001: Pilot PDK, shuttle, die split and tile shape

- Status: Accepted
- Date: 2026-12-15
- Deciders: the user (block shape, approved 2026-12-15 [A3]); chief-architect (drafted; proposed 4x2 [S3])
- Stage: S3
- Related: REQ-PROC-001, REQ-PROC-003, REQ-AREA-001, REQ-AREA-002, REQ-MEM-001, REQ-MEM-007, REQ-IF-005, REQ-IF-006, REQ-IF-007, RISK-004, RISK-007, RISK-008, RISK-010, RISK-011

## Context

The owner fixed the pilot route before S1: open shuttle, Sky130, Tiny Tapeout [S1]. S1 scored TTSKY27a and TTSKY27b at 3.90 each and chipIgnite CI2705 at 3.60, and picked TTSKY27a, with TTSKY27b as backup and CI2705 as the alternate [S2]. The thermopile array is a MEMS structure Sky130 cannot make, and the Tiny Tapeout analog path is limited to 500 ohm, 5 pF and 4 mA [S2]. So the sensor, front end, ADC and calibration flash sit off-chip on a carrier board (RISK-008).

S1 sized the die at 0.056 mm² of cells, 81.26% of a 3x2 block at 60% utilisation [S2]. The S3 budget, with cell areas re-read from the PDK, gives 0.0647 mm² [S3]. That fills 3x2 to 93.87% [S3]. The Tiny Tapeout rule of thumb of about 320 flip-flops per tile [S4] puts the 2114 register bits at about 6.6 tiles [S3]. Without a decision, REQ-AREA-001 and REQ-AREA-002 would freeze at a fit that S5 synthesis is likely to break.

## Options

| Option | Summary | For | Against | Evidence |
| --- | --- | --- | --- | --- |
| A | 3x2 block (6 tiles) | Smallest booking; the tool's minimum fit | 93.87% fill on a Low-confidence estimate; no room for growth. Rejected: too tight | [S3], RISK-007 |
| B | 4x2 block (8 tiles), the chief architect's proposal | 70.0% fill, 30% estimate reserve; about EUR 140 more than A | No room for added on-chip features. Rejected by the user in favour of D | [S2][S3] |
| C | 6x2 block (12 tiles) | Safe against the rule of thumb (about 6.6 tiles of storage) | Middle ground the user did not prefer. Rejected | [S3][S4] |
| D | 8x2 block (16 tiles), 1 slot, the largest Sky130 shape | 34.65% fill, 0.1220 mm² headroom; room to add on-chip features later without changing the booking | About EUR 560 more than B (EUR 70 per tile, unverified for digital tiles); a long, thin block to floorplan | [S2][S3][S5] |
| E | Shrink to fit 3x2 (latch stores or a bit-serial datapath) | Keeps 6 tiles | Latch timing in the open flow and the bit-exact proof (REQ-PERF-006); saving about a quarter of storage. Rejected | [S4] |
| F | chipIgnite CI2705 own die (up to 15 mm²) | No tile limit, QFN parts | USD 14,950 silicon, USD 265.19 K total NRE against USD 218.35 K. Kept as cross-programme alternate | [S2] |
| G (do nothing) | Keep 3x2 and revisit after synthesis | No change now | A frozen SRS with a fit likely to fail; later change needs an ECO. Rejected | [S3] |

## Decision

The user chose option D on 2026-12-15 [A3]. The pilot is Tiny Tapeout TTSKY27a on Sky130: a digital-only die booked as an 8x2 block of 16 tiles in 1 slot [S5][A3].

- The die holds readout control, calibration, presence, count, overheat alarm and the I2C target.
- The thermopile array, front end, 16-bit ADC and SPI calibration flash sit on the carrier board (REQ-NUM-004, REQ-PROC-003).

The deciding criterion is room to add on-chip features later at a small silicon cost: 16 tiles at EUR 70 is EUR 1120 [S2][A1]. Block outline: 1378.16 × 225.76 µm = 311133.4 µm² [S5]. Usable area at 60% is 186680.0 µm², and the 0.0647 mm² estimate fills 34.65% of it [S3]. TTSKY27b stays the same-programme backup and CI2705 the cross-programme alternate [S2].

## Consequences

- Positive: RISK-007 is retired for the current scope. The `Area (pilot)` root of LIR-PR-PPA-BUDGET is the 8x2 outline, so G2 `budget_valid` checks the fit. Later feature additions fit without re-booking.
- Negative and accepted trade-offs: about EUR 560 more silicon than 4x2 [S2][A1]. A wider block has longer routes for clock and I2C. Pilot power, accuracy and NETD are still not proven by the pilot (RISK-001, RISK-008).
- Follow-ups:
  - Requirements engineer: REQ-AREA-001 to a cell area of at most 0.1867 mm² (8x2 usable at 60%); REQ-AREA-002 to at most 16 tiles in an 8x2 block; the SRS pilot scope text; PRD PR-026 and PR-024 to the 8x2 block.
  - Product manager: update the NRE silicon line (16 tiles [A1]) and the tile-fit block in fixed 8x2 terms.
  - Program manager: close or re-score RISK-007; re-read the Tiny Tapeout digital tile price for 16 tiles (RISK-011).
- How to revisit:
  - A TTSKY27a date change that misses the 2027-04-30 GDS-ready date (RISK-004): move to TTSKY27b.
  - Tiny Tapeout terms unsuitable for a commercial project (RISK-011): move to CI2705.
  - An 8x2 booking refused or priced far above EUR 70 per tile [A1]: fall back to option B.

## Assumptions

- [A1] Digital tile price EUR 70 per tile, as in LIR-PR-NRE-COST-MODEL A12 (unverified for digital tiles). 16 tiles is EUR 1120, against EUR 560 for 4x2.
- [A2] 60% placement utilisation, as in LIR-PR-PPA-BUDGET A2.

- [A3] The user's decision of 2026-12-15, relayed by the coordinating session: 8x2 block, 16 tiles, 1 slot.

## Sources

- [S1] Project `CLAUDE.md`, project settings: shuttle tinytapeout-sky130, PDK sky130, pilot open-shuttle as owner-fixed settings.
- [S2] `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL): shuttle scores and selection, tile fit at 0.056 mm², EUR 70 per tile (unverified for digital), analog path limits, pilot totals USD 218.35 K and USD 265.19 K.
- [S3] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET): pilot area tree (64692.1 µm²); `tile_fit.py` runs of 2026-12-15 (3x2 93.87%; 4x2 usable 0.0925 mm²; fixed 8x2 capacity 0.1867 mm², headroom 0.1220 mm²); 2114 register bits.
- [S4] Tiny Tapeout memory specification, accessed 2026-12-15: about 320 flip-flops per tile; up to 512 latch bits per tile. https://tinytapeout.com/specs/memory/
- [S5] Tiny Tapeout tt-support-tools, `tech/sky130A/tile_sizes.yaml`, accessed 2026-12-14: 8x2 block outline 1378.16 × 225.76 µm; 8x2 is the largest Sky130 shape. https://github.com/TinyTapeout/tt-support-tools/blob/main/tech/sky130A/tile_sizes.yaml
