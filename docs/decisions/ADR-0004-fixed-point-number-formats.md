# ADR-0004: Fixed-point number formats of the pipeline

- Status: Accepted
- Date: 2026-12-15
- Deciders: chief-architect (technical choice within the SRS; no scope, cost or schedule change)
- Stage: S3
- Related: REQ-NUM-001, REQ-NUM-002, REQ-NUM-003, REQ-NUM-004, REQ-MEM-002, REQ-MEM-003, REQ-PERF-006, REQ-PERF-007, REQ-PERF-008

## Context

The SRS requires a 16-bit fixed-point pipeline (REQ-NUM-001), a 0.25 °C output step (REQ-NUM-002), 12-bit stored pixels (REQ-NUM-003) and 16-bit coefficients streamed per frame (REQ-MEM-003) [S1]. The pilot must match a Python golden model bit-exact (REQ-PERF-006) [S1], so every format, rounding and saturation rule must be fixed before the golden model is written. The output range must cover the 0 to 100 °C of the pilot accuracy row and the −20 to 85 °C ambient [S1].

## Options

| Option | Summary | For | Against | Evidence |
| --- | --- | --- | --- | --- |
| A | Store calibrated temperatures as 12-bit signed Q10.2 (0.25 °C LSB); raw 16-bit ADC words stream through unstored | Fits 768 bits per frame; the step equals REQ-NUM-002; range −512 to +511.75 °C | Background adaptation finer than 0.25 °C needs a step rule, not a fractional IIR | [S1][S2] |
| B | Store raw 12-bit ADC counts (truncated from 16) and calibrate on readout | Keeps raw data on-chip | Loses 4 ADC bits; calibration runs twice per frame | [S1] |
| C | 16-bit stored pixels | Simplest datapath | 2048 bits for frame and background alone, the whole REQ-MEM-001 cap | [S2] |
| D (do nothing) | Let RTL choose | — | No golden model can be bit-exact without fixed formats | [S1] |

## Decision

We choose option A, with these formats:

| Quantity | Format | Notes |
| --- | --- | --- |
| Raw pixel and ambient counts | 16-bit unsigned integer | From the external ADC (pilot) or on-chip ADC (production), not stored |
| Offset coefficient | 16-bit signed integer, ADC counts | One per pixel, from flash (pilot) or OTP (production) |
| Gain coefficient | 16-bit unsigned Q4.12 | One per pixel |
| Products and sums | 32-bit signed accumulator | No overflow for 16 × 16 products plus ambient term |
| Linearisation | 16-segment piecewise-linear table of 16-bit entries | Same table format in pilot and production |
| Stored frame and background pixel | 12-bit signed Q10.2, 0.25 °C LSB | Round half up, then saturate to the 12-bit range |
| Frame register output | 16-bit signed, 0.25 °C LSB, sign-extended from Q10.2 | 128 bytes for 64 pixels (REQ-IF-003) |
| Background update | ±1 LSB per frame toward the current pixel, at a programmable frame interval | Avoids fractional background bits |

The deciding criteria are the 2048-bit pixel-state cap (REQ-MEM-001) and an output step equal to REQ-NUM-002, while keeping all 16 ADC bits into calibration.

## Consequences

- Positive: frame and background fit 1536 bits [S2]; the golden model has one documented rounding and saturation rule.
- Negative and accepted trade-offs: stored pixels hold calibrated values, not raw counts. Raw frames are visible only through raw-frame injection and the ADC stream, not as stored data.
- Follow-ups: the requirements engineer rewords REQ-NUM-003 from "raw or background pixel" to "calibrated or background pixel". The golden model (REQ-SW-002) implements this table. S4 checks the Q4.12 gain range against the partner die's responsivity spread.
- How to revisit: a production accuracy analysis showing 0.25 °C quantisation is too coarse for REQ-PERF-008, or a gain spread above the Q4.12 range of 0 to 16.

## Assumptions

- [A1] A gain range of 0 to 16 in Q4.12 covers pixel responsivity spread; to be checked against die data (RISK-010).

## Sources

- [S1] `docs/product-research/requirements/srs.md` (LIR-PR-SRS): REQ-NUM-001 to REQ-NUM-004, REQ-MEM-001 to REQ-MEM-003, REQ-PERF-006 to REQ-PERF-008, REQ-REL-001.
- [S2] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET): Pixel-state storage (pilot) tree.
