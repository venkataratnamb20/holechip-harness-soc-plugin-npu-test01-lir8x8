# Power-state specification: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-POWER-STATES | 1.0 | Approved | 2026-12-15 | requirements-engineer |

**Product:** LIR, an eight-by-eight thermopile-array sensor SoC (kind SoC, not an NPU)
**Accountable:** chief-architect
**Integration:** a sensor device behind an I2C link with an interrupt pin; the host is a microcontroller or room controller, not a PCIe or AXI host.
**Inputs:** `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET), `docs/product-research/requirements/srs.md` (LIR-PR-SRS), `docs/product-research/requirements/prd.md` (LIR-PR-PRD)

Power numbers are the budget roots (the caps) of the trees `Power`, `Idle power`, `Retention power` and `Duty-cycle average power`; the allocated sums are given in the descriptions. Latencies are the roots of the `Idle`, `Sleep` and `Off` entry and exit latency trees. All numbers are at 3.3 V (production) or 1.8 V (pilot), typical corner, 25 °C [S1].

## 1. Production device states

| State | Description | Power | Unit | Entry latency | Exit latency | Wake sources | Req |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Active | Front end, ADC, pipeline and main oscillator running at 10 frames/s [S3]; cap 5 mW, 3.85 mW allocated (budget tree `Power (production)`) [S1] | 5 [S1] | mW | — | — | — | REQ-PWR-001, REQ-PWR-006 |
| Idle | Front end and ADC powered down, bias warm, main oscillator running, digital clocks gated, results readable over I2C; all state kept; cap 0.5 mW, 0.45 mW allocated (tree `Idle power (production)`) [S1] | 0.5 [S1] | mW | <= 200 µs [S1] | <= 2000 µs [S1] | Frame timer, I2C access, host start command | REQ-PWR-003 |
| Sleep | Front end, ADC, main oscillator and main regulator off; always-on domain keeps 984 bits of 1100-bit cap (768-bit background, 140 configuration bits, 76 status and result bits), wake oscillator, wake timer and I2C address match; cap 20 µW, 16 µW allocated (tree `Retention power (production)`) [S1] | 20 [S1] | µW | <= 1000 µs [S1] | <= 5000 µs [S1] | Wake timer, I2C address match | REQ-PWR-002, REQ-PWR-004, REQ-MEM-006, REQ-CLK-003 |
| Off | Supply removed by the host; nothing kept; calibration stays in the on-chip OTP and result-only mode returns to its default on power-up | 0 [A1] | µW | 0 µs [S1] | <= 10000 µs [S1] | Supply applied | REQ-PWR-003, REQ-MEM-005 |

## 2. Pilot tile states

The pilot has only active and idle: it has no power switch, retention or DVFS, and the Tiny Tapeout clock and reset come from the demo board [S1]. Sleep and off are production states only.

| State | Description | Power | Unit | Entry latency | Exit latency | Wake sources | Req |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Active (pilot) | Pipeline, SPI master, I2C target and stores clocked at 10 MHz while running WL-15 at 1.8 V; cap 1 mW, 0.75 mW allocated (tree `Power (pilot)`) [S1] | 1 [S1] | mW | — | — | — | REQ-PWR-007, REQ-CLK-001 |
| Idle (pilot) | Pipeline and store clocks gated between frames; clock root, frame timer and I2C target running; all state kept; cap 0.3 mW, 0.27 mW allocated (tree `Idle power (pilot)`) [S1] | 0.3 [S1] | mW | <= 1 cycle [S1] | <= 1 cycle [S1] | Frame timer, I2C access, rst_n | REQ-PWR-007, REQ-CLK-001 |

## 3. Host mapping

- The host sees no ACPI or PCIe states; it sees the I2C register map (REQ-IF-003) and the interrupt pin (REQ-IF-002). Active and idle alternate under the device's own frame timer; the host does not drive each frame [S3].
- Sleep maps to the deep-sleep mode of a microcontroller host: the host enters sleep with a sleep-request bit in the mode register (1 bit of the 20 mode and control bits) [S1] or lets the wake timer (REQ-CLK-003) run it, and wakes the device by an I2C access that matches the address [S1].
- Off is the host switching the supply (REQ-PWR-003). The first I2C read after sleep returns the retained results of the last frame, not a new frame [S1].
- The pilot maps to the demo board: clock stopped by the board is not a budgeted state; reset is `rst_n` [S1].

## 4. Transitions

| From | To | Trigger | Sequence | Latency bound |
| --- | --- | --- | --- | --- |
| Active | Idle | Frame done | Finish conversion and store results (20 µs); power down front end and ADC (100 µs) [S1] | <= 200 µs [S1] |
| Idle | Active | Frame timer or host start | Power up front end and ADC (500 µs); front-end settling (1000 µs) [S1] | <= 2000 µs [S1] |
| Idle or Active | Sleep | Sleep request or wake-timer program | Abort conversion and store results (20 µs); power down front end and ADC (100 µs); switch to wake oscillator (100 µs); gate main regulator (100 µs) [S1] | <= 1000 µs [S1] |
| Sleep | Idle | Wake timer or I2C address match | Main regulator ramp (1000 µs); main oscillator start (500 µs); release digital and ready I2C (100 µs) [S1]; first I2C read then returns retained results | <= 5000 µs [S1] |
| Any | Off | Host removes supply | None on the device side [S1] | 0 µs [S1] |
| Off | Idle | Supply applied | Supply ramp and power-on reset (2000 µs); main oscillator start (500 µs); load trims from OTP (1000 µs); default configuration and ready I2C (100 µs) [S1] | <= 10000 µs [S1] |
| Active (pilot) | Idle (pilot) | Frame done | Clock gating | <= 1 cycle [S1] |
| Idle (pilot) | Active (pilot) | Frame timer | Clock enable | <= 1 cycle [S1] |

The sleep-exit bound of 5000 µs equals the 5 ms of REQ-PWR-004, and the allocated 1600 µs leaves 3400 µs of margin [S1]. There is no secure boot in the product; the only restore is the OTP trim load inside the off-exit bound, and the 984 retained bits need no restore on sleep exit.

## 5. Duty-cycle average power

Usage profile of REQ-PWR-005: one frame per second with sleep between frames, set by the budget [S1].

| Phase | Residency | State power | Contribution |
| --- | --- | --- | --- |
| Active frame | 100 ms [S1] | 5 mW [S1] | 500 µW [S1] |
| Wake | 5 ms [S1] | 5 mW [S1] | 25 µW [S1] |
| Sleep | 895 ms [S1] | 20 µW [S1] | 17.9 µW [S1] |
| Sum | 1000 ms | — | 542.9 µW [S1] |

The sum is 542.9 µW against the 600 µW cap of REQ-PWR-005 and the 550 µW after margin [S1]. At the allocated 3.85 mW the sum falls to 422.2 µW [S1]. This is the figure of merit for a battery node; the 5 mW peak is not.

## 6. DVFS operating points

| Point | Voltage | Clock | Power | Phase |
| --- | --- | --- | --- | --- |
| Production | 3.3 V ±10% [S2] | About 8 MHz on-chip oscillator [S1] | 5 mW cap [S1] | All active frames |
| Pilot | 1.8 V [S4] | 10 MHz [S3] | 1 mW cap [S1] | All active frames |

Neither device scales voltage or frequency: one point each. The production oscillator is trimmed from OTP data (REQ-CLK-002) [S1]. The pilot voltage is the Sky130 high-density cell supply of the PDK [S4].

## 7. Platform hooks

- No LTR, no ACPI wake and no throttle input: the host is a controller, not a PC.
- Interrupt output asserts on a presence, count or alarm event and so doubles as the wake request to the host (REQ-IF-002).
- Host-writable sleep request, wake timer interval 0.1 s to 60 s (REQ-CLK-003) [S2].
- Temperature: operation over -20 to 85 °C ambient; sleep leakage at 85 °C is the risk to REQ-PWR-002 [S1][S2]. The budget holds a 15% margin on the sleep cap for it.

## Sources

- [S1] `docs/product-research/requirements/ppa-budget.md` (LIR-PR-PPA-BUDGET), read 2026-12-15: trees `Power`, `Idle power`, `Retention power`, `Duty-cycle average power`, `Idle`, `Sleep` and `Off` entry and exit latency, `Retained state`, `Frame time`, `Frame cycles (pilot)` and its assumptions A6, A7, A11 to A14. The budget's own basis is Low confidence estimates with no synthesis or analog design behind them.
- [S2] `docs/product-research/requirements/srs.md` (LIR-PR-SRS), read 2026-12-15: REQ-PWR-001 to REQ-PWR-007, REQ-MEM-005, REQ-MEM-006, REQ-CLK-001 to REQ-CLK-003, REQ-REL-001.
- [S3] `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE), read 2026-12-15: WL-04 10 frames/s, WL-10 and WL-11 power, WL-15 10 MHz pilot clock.
- [S4] SkyWater PDK documentation, foundry-provided standard cell libraries (`sky130_fd_sc_hd` at 1.8 V), https://skywater-pdk.readthedocs.io/en/main/contents/libraries/foundry-provided.html (as cited in the budget).

## Assumptions

- [A1] Off-state power of 0 µW: the host removes the supply, so the device draws nothing by definition. Requirements-engineer; no budget tree exists for it.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-15 | requirements-engineer | First draft from LIR-PR-PPA-BUDGET: four production states, two pilot states, transitions, duty-cycle average |
| 1.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
