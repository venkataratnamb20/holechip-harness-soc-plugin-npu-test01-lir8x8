# Business case: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-BUSINESS-CASE | 2.1 | Draft | 2026-12-15 | product-manager |

**As of:** 2026-12-15 (current). **Business model:** commercial (module sales). **Pilot:** open-shuttle, Sky130, Tiny Tapeout TTSKY27a.
Inputs: `LIR-PR-IDEATION` [S1], `LIR-PR-MARKET-SIZING` [S2], `LIR-PR-WORKLOAD-CATALOGUE` [S3], `LIR-PR-NRE-COST-MODEL` [S4], `LIR-PRG-RISK-REGISTER` [S5]; all passed `npu-trace validate` on 2026-12-14.

## Problem

HVAC, building-automation and appliance OEMs want room occupancy, head counts and hot-spot alarms without cameras. Today they buy an 8x8 thermopile array that outputs temperature frames over I2C and write their own presence, counting and overheat firmware on the host microcontroller, which must wake for every frame [S1]. Every OEM repeats that work, and the thermal frame leaves the sensor [S1]. The jobs to be done and the pursued ideas are IDEA-01 (occupancy and people counting) and IDEA-02 (overheat and hot-spot monitoring) [S1].

## Solution

A two-die thermal sensor module: a partner 8x8 thermopile die plus the LIR SoC, which calibrates the frame and reports presence (WL-01, WL-02), people count (WL-03, WL-04), calibrated temperatures (WL-05, WL-06) and an overheat alarm (WL-07, WL-08) over an I2C target with an interrupt pin (WL-12) [S3]. The host reads an answer instead of running analytics, and can sleep between events.

Plan: first a digital pilot of the readout, calibration and analytics engine on Sky130 through Tiny Tapeout TTSKY27a, with the sensor, front end and ADC on a carrier board (WL-14, WL-15) [S3][S4]; then, if the conditions below hold, a production ASIC with an on-chip front end and ADC on a commercial mixed-signal node, packaged with the partner die [S4].

## MVP scope

The declaration lives in `LIR-PR-IDEATION` and `LIR-PR-MRD`; it is copied, not changed, here. Market reference: Panasonic Grid-EYE (AMG8833) [S1].

| Aspect | Market reference | MVP | Scale | Why |
| --- | --- | --- | --- | --- |
| Pixel array | Grid-EYE: 64 thermopile elements, 8x8 [S1] | 8x8 kept, on an external partner die [S1] | Kept in count; moved off-chip | MEMS cannot be made on Sky130 (RISK-008) |
| Analog front end and ADC | Grid-EYE: integrated, digital I2C readout [S1] | Pilot: external ADC over SPI; production: on-chip [S1] | Removed from the pilot die | Tiny Tapeout analog path limits [S1] |
| Frame rate | Grid-EYE: 1 or 10 frames/s [S1] | 10 frames/s (WL-04) | Kept | Counting moving people |
| Temperature accuracy | Grid-EYE: ±2.5 °C [S1] | Pilot ±3 °C (WL-05); production ±2.5 °C (WL-16) | Pilot relaxed; production kept | Set by the external sensor and ADC in the pilot; production matches the part it replaces (MR-014) |
| Host interface | Grid-EYE: I2C [S1] | I2C target plus interrupt (WL-12) | Kept | Drop-in for host designs |
| On-sensor analytics | Grid-EYE: temperature frame readout [S1] | Presence, count and hot-spot flag (WL-01, WL-03, WL-07) | Added | The differentiating job |

What the scaling saves and costs: moving the array, front end and ADC off the pilot die keeps the pilot to one Tiny Tapeout slot, an 8x2 block of 16 tiles (ADR-0001), whose silicon costs about USD 1.23 K and whose total NRE is USD 219.31 K [S4], instead of an analog-heavy die that the shuttle's analog path could not support [S4]. It gives up any pilot evidence on NETD (WL-06) and front-end power (WL-10, WL-11), which stay production risks (RISK-001, RISK-008). The relaxed ±3 °C pilot accuracy is a pilot-only scale; S2 set the production accuracy to ±2.5 °C (WL-16) [S3].

## Why now

- The market for industrial and consumer thermopile array sensors grows at a 9.28% CAGR from USD 564.5 M in 2025 [S6], and lists Smart Building and HVAC as an end-use [S6].
- Open Sky130 silicon is affordable for a small digital pilot: Tiny Tapeout states EUR 70 per tile [S7] (digital price unverified, `LIR-PR-NRE-COST-MODEL` A12), with the next Sky130 run, TTSKY27a, due in May 2027 [S8].
- Camera-based occupancy sensing meets privacy objections in offices; low-resolution thermal sensing that reports only counts avoids them [A1].

## Market

Copied from `LIR-PR-MARKET-SIZING` [S2]; confidence Low.

| Segment | TAM | SAM | SOM (year 3) |
| --- | --- | --- | --- |
| Smart building and HVAC occupancy (IDEA-01) | USD 36–72 M [S2] | USD 14.4–28.8 M [S2] | USD 0.43–0.86 M [S2] |
| Appliance and cabinet overheat (IDEA-02) | USD 54.00 M [S2] | USD 16.20 M [S2] | USD 486.00 K [S2] |
| Both | USD 90–126 M [S2] | USD 30.6–45.0 M [S2] | USD 0.68–2.25 M, base USD 1.35 M [S2] |

## Competition summary

From the S2 competitive brief [S10] and scorecard [S9], as corrected under ECO-001 from the vendor datasheets read on 2026-12-15 [S11]:

- Twelve products are listed and seven scored. Confidence is now High for COMP-melexis-mlx90642 (and the unscored COMP-melexis-mlx90641), Medium for COMP-panasonic-grid-eye-amg8833, COMP-heimann-sensor-htpa8x8d, COMP-melexis-mlx90640, COMP-omron-d6t-44l-06 and COMP-milesight-vs351, and Low for the rest [S10].
- No sensor component (COMP-panasonic-grid-eye-amg8833, COMP-melexis-mlx90640, COMP-melexis-mlx90642, COMP-heimann-sensor-htpa8x8d, COMP-omron-d6t-44l-06, COMP-eps-global-paf9701c1) documents a presence, count or alarm output; they all score 1 on on-sensor answers against OURS 8 [S9][S11]. The Grid-EYE has an INT pin whose function its datasheet does not describe [S11]. The only on-device counter is a finished node, COMP-milesight-vs351, at 6: it uses PIR for presence and states detection rates of up to 95% (multiple people) and up to 99% (single person); the earlier 80 to 90% figure is not in its datasheet [S10][S11].
- Accuracy: LIR scores 4 from the production limit of ±2.5 °C (WL-16) [S3][S9]. Grid-EYE states a typical ±2.5 °C with no conditions, so the equal scores are not parity of claims; COMP-melexis-mlx90640 and COMP-melexis-mlx90642 state ±1.5 °C pixel accuracy in zone 1 and score 6.7 [S9][S11].
- Noise: the LIR target of 0.25 K NETD at 10 frames/s (WL-06) trails Grid-EYE at 0.16 K typ (centre 4 pixels) and COMP-melexis-mlx90642 at 0.179 K restated from its table average; LIR scores 6.4 against 10 and 8.9 [S9][S11]. LIR also trails on frame rate (7 against 9) and openness and ecosystem (5 against 8) [S9].
- Power: COMP-melexis-mlx90642 sleeps at 2 µA typ, about 6.6 µW at 3.3 V, which undercuts the LIR sleep target of 20 µW (WL-11); the two are not like for like because LIR keeps state in sleep, but sleep power is no longer a claim LIR can make [S10][S11]. Grid-EYE sleeps at 0.2 mA typ [S11]. In normal operation MLX90642 draws 92.4 mW typ against the 5 mW LIR target [S10].
- Price: distributor listings of USD 18.43 at 1000 (COMP-panasonic-grid-eye-amg8833) and USD 28.40 at 100 (COMP-melexis-mlx90640) sit above the USD 12 ASP [S10][S2]; on the scorecard this is parity, 7 against 6.5 [S9].
- Threats: COMP-melexis-mlx90642 with better noise and accuracy on High-confidence evidence; Grid-EYE as the price, noise and host-compatibility anchor; finished counting nodes such as COMP-milesight-vs351, which is result-only de facto [S10].

## Costs

Copied from `LIR-PR-NRE-COST-MODEL` [S4].

| Item | Value |
| --- | --- |
| Pilot, Tiny Tapeout TTSKY27a (8x2, 16 tiles) | USD 219.31 K base; USD 159.31–309.31 K range [S4] |
| Pilot alternative, chipIgnite CI2705 | USD 265.19 K [S4] |
| Production NRE (estimate, not quotes) | USD 3.68 M base; USD 3.06–4.62 M range [S4]; unit cost holds for the 5.0 mm2 planning die, not for a die near the 16 mm2 cap [S4] |
| Production unit economics | ASP USD 12, unit cost USD 7, margin USD 5 a module [S2][S4] |
| Production break-even | 736,320 modules [S4] |

## Value scenarios

Arithmetic: units a year = SOM ÷ ASP of USD 12 [S2]; gross profit a year = units × unit margin of USD 5 [S4]; years to recover = production NRE of USD 3.68 M [S4] ÷ gross profit. The scenarios ignore the cost of capital, price erosion, the pilot NRE and the ramp before year 3 [A2].

| Scenario | SOM in the third year | Units a year | Gross profit a year | Years to recover production NRE |
| --- | --- | --- | --- | --- |
| Low | USD 675.00 K [S2] | 56.25 K [S2] | USD 281.25 K [S2][S4] | 13.1 [S2][S4][A2] |
| Base | USD 1.35 M [S2] | 112.5 K [S2] | USD 562.50 K [S2][S4] | 6.5 [S2][S4][A2] |
| High | USD 2.25 M [S2] | 187.5 K [S2] | USD 937.50 K [S2][S4] | 3.9 [S2][S4][A2] |

Plainly: only the high case recovers the production NRE inside a typical five-year module life [A2]. The base case needs either a larger obtainable share, a higher margin or a lower production NRE. The pilot itself earns nothing; pilot chips are engineering samples.

## Risks

Existing register rows [S5]:

- RISK-008: the thermopile array is MEMS and cannot be made on Sky130; the pilot is the digital SoC with external sensor and ADC (this case adopts that split).
- RISK-007: on the S3 cell area a 3x2 block would be 93.87% full; the user fixed the pilot at 8x2 (the largest Sky130 shape), 34.65% full [S4].
- RISK-004: TTSKY27a has a May 2027 month-only deadline [S4]; TTSKY27b and chipIgnite CI2705 are the backups.
- RISK-001: Sky130 pilot data cannot prove production NETD and power.

S1 and S2 risks filed by the program manager on 2026-12-15 [S5]:

- RISK-009: building attach rate and device counts are unsourced; the SOM could be half the base [S2].
- RISK-010: no raw-output thermopile die source found for the pilot board or production [S10].
- RISK-011: Tiny Tapeout Sky130 commercial-use terms and digital tile price unconfirmed [S4].
- RISK-012: production payback exceeds five years in the base case (Value scenarios).
- RISK-013: the scorecard lead rests on one criterion scored from Low-confidence targets [S9].
- RISK-014: LIR trails Melexis on accuracy and noise; WL-16 depends on an undesigned front end [S9]. ECO-001 widens it: the noise target also trails Grid-EYE (0.16 K typ against 0.25 K) [S11].
- RISK-015: the USD 12 ASP is a target and the USD 7 unit cost is unquoted [S4].
- RISK-016: the privacy lead rests on the absence of a competitor counter-example [S9]. ECO-001 found one in part: COMP-milesight-vs351 is result-only de facto, so the lead holds only against sensor components [S10][S11].
- RISK-017: competitor figures may move the scorecard [S10]. After ECO-001 COMP-melexis-mlx90642 is High confidence and places 2 and 3 are 0.01 apart [S9]; the Grid-EYE INT pin function and pixel register format remain open [S11]. The register update is the program manager's.

## S2 refresh

- Refreshed on 2026-12-15 from the competitive brief `docs/product-research/competition/competitive-brief.md` [S10] and the scorecard `docs/product-research/competition/scorecard.md` [S9].
- Weighted totals after ECO-001 (edge profile, adjusted for evidence confidence) [S9]:

  | Rank | Product | Raw total | Confidence | Adjusted total |
  | --- | --- | --- | --- | --- |
  | 1 | OURS | 7.02 | Low (0.70) | 4.91 [S9] |
  | 2 | COMP-melexis-mlx90642 | 4.50 | High (1.00) | 4.50 [S9] |
  | 3 | COMP-panasonic-grid-eye-amg8833 | 5.29 | Medium (0.85) | 4.49 [S9] |
  | 4 | COMP-milesight-vs351 | 5.07 | Medium (0.85) | 4.31 [S9] |
  | 5 | COMP-heimann-sensor-htpa8x8d | 4.69 | Medium (0.85) | 3.99 [S9] |

  Under the Embedded weight profile OURS stays first at 5.10 against 5.01 for COMP-panasonic-grid-eye-amg8833 [S9]. Places 2 and 3 are 0.01 apart and flip with small input changes [S10].
- ECO-001 corrections from the vendor datasheets [S11]: Grid-EYE now has a published NETD (0.16 K typ at 10 frames/s) and leads noise; Melexis accuracy and noise were restated from headlines to table values (±1.5 °C pixel accuracy; MLX90642 0.179 K at 10 frames/s); MLX90642 power is 92.4 mW typ and its sleep 2 µA typ; the VS351 figures are PIR presence and "up to" 95% and 99% detection rates. The lead still rests on one criterion: on-sensor answers, weight 0.25, OURS 8 against 6 for COMP-milesight-vs351 and 1 for every sensor component [S9]. Without it OURS (6.69) is level with Grid-EYE (6.72) on the re-weighted remaining criteria [S10].
- Gaps LIR must accept: the 0.25 K NETD target (WL-06) trails Grid-EYE (0.16 K) and MLX90642 (0.179 K); the ±2.5 °C limit (WL-16) trails Melexis ±1.5 °C pixel accuracy and is not parity with Grid-EYE's typical ±2.5 °C; the MLX90642 sleep of 2 µA undercuts the 20 µW LIR sleep target [S10][S11].
- Positioning: the first thermal-array sensor component that answers presence, count and overheat on the sensor over I2C, and can run as a result-only I2C sensor component, so the host never runs thermal analytics or sees a frame unless it asks; priced below the 8x8 reference. LIR does not claim accuracy, noise or sleep-power leadership, nor accuracy parity with Grid-EYE [S10].
- What changed: pilot condition 1 is met, since the scorecard shows every competing sensor component leaves presence and counting to the host [S9]. Production accuracy is tightened to ±2.5 °C (WL-16, MR-014) [S3]. MRD needs MR-014 to MR-017 were added (accuracy parity, published test set, host driver, faster readout). The die-agnostic supply differentiator was dropped because S2 found no raw-output die source [S10], which raises the die-supply risk. Distributor prices of USD 18.43 and USD 28.40 [S10] support the USD 12 ASP as competitive but do not change the market sizing or the value scenarios; the base case still pays back in 6.5 years [S2][S4].
- Recommendation: unchanged in kind (pilot and production both Go with conditions). ECO-001 moves the totals but not the leader, and leaves the value scenarios unchanged; it weakens the privacy claim and makes noise a production gap, recorded in production condition 3 below [S9][S11].

## Recommendation

- **Pilot: Go with conditions.**
  1. Met in S2: the scorecard shows every scored sensor component at 1 of 10 on on-sensor answers [S9]. Keep the lead credible: S3 records a test set for WL-01 and WL-03 before any external claim (MR-015, checked at G2).
  2. A thermopile die or raw-output array source for the carrier board is named before G2 (checked at G2).
  3. The S3 PPA budget keeps the pilot cell area within the 8x2 Tiny Tapeout block in 1 slot [S4] (checked at G2, `budget_valid`).
  4. The Tiny Tapeout calculator confirms a Sky130 tile price within twice the EUR 70 assumed [S4][S7] (checked before the TTSKY27a submission).
- **Production: Go with conditions** (decided after the pilot, not at G1).
  1. OEM interviews support a building attach rate of at least 10% and an ASP of at least USD 12 ([A2] and [A3] of `LIR-PR-MARKET-SIZING`).
  2. A partner die quote and package estimate give a unit cost of at most USD 7 [S4], with at least one named raw-output thermopile die source (none found in S2 [S10]).
  3. The production front end reaches the WL-16 accuracy of ±2.5 °C and the WL-06 NETD of 0.25 K [S3] in the front-end feasibility study, and that study states how far the noise target trails Grid-EYE's 0.16 K [S11].
  4. With those, the recomputed payback is at most 5 years of year-3 SOM volume [A2].

## Sources

- [S1] Project file `docs/product-research/concept/ideation.md` (LIR-PR-IDEATION): pursued IDEA-01 and IDEA-02; problem framing; MVP scope against Grid-EYE (64 thermopile elements in 8x8, 1 or 10 frames/s, I2C, ±2.5 °C); Tiny Tapeout analog limits (500 ohm, 5 pF, 4 mA, 6 pins).
- [S2] Project file `docs/product-research/concept/market-sizing.md` (LIR-PR-MARKET-SIZING): TAM, SAM and SOM ranges; module ASP USD 12; year-3 SOM USD 0.675, 1.35 and 2.25 M in the low, base and high cases (56.25 K, 112.5 K and 187.5 K modules).
- [S3] Project file `docs/product-research/concept/workload-catalogue.md` (LIR-PR-WORKLOAD-CATALOGUE): use cases WL-01 to WL-16 (WL-16 production accuracy ±2.5 °C).
- [S4] Project file `docs/product-research/concept/nre-cost-model.md` (LIR-PR-NRE-COST-MODEL): pilot USD 219.31 K on an 8x2 block of 16 tiles (range 159.31–309.31 K), chipIgnite USD 265.19 K, production USD 3.68 M (range 3.06–4.62 M, unchanged by the 16 mm2 die cap of ADR-0003, planning die 5.0 mm2), unit cost USD 7, margin USD 5, break-even 736,320 modules; 8x2 is 34.65% full; TTSKY27a selected.
- [S5] Project file `docs/program/risk-register.md` (LIR-PRG-RISK-REGISTER): RISK-001, RISK-004, RISK-007, RISK-008 and, from 2026-12-15, RISK-009 to RISK-017.
- [S6] pmarketresearch, "Worldwide industrial use and consumer electronics thermopile infrared array sensors market research", updated 2026-06-12, retrieved 2026-12-14: USD 564.5 M in 2025, CAGR 9.28% to 2032; Smart Building and HVAC application. https://pmarketresearch.com/worldwide-industrial-use-and-consumer-electronics-thermopile-infrared-array-sensors-market-research/
- [S7] Tiny Tapeout, analog specifications page, retrieved 2026-12-14: EUR 70 per tile (analog minimum EUR 140). https://tinytapeout.com/specs/analog/
- [S8] Tiny Tapeout, shuttle runs page, retrieved 2026-12-14: TTSKY27a submission May 2027, estimated shipping November 2027; dates are estimates. https://www.tinytapeout.com/runs
- [S9] Project file `docs/product-research/competition/scorecard.md` (LIR-PR-SCORECARD), ECO-001 revision read 2026-12-15: adjusted totals OURS 4.91 (raw 7.02, Low, 0.70), COMP-melexis-mlx90642 4.50 (raw 4.50, High, 1.00), COMP-panasonic-grid-eye-amg8833 4.49 (raw 5.29, Medium, 0.85), COMP-milesight-vs351 4.31 (raw 5.07), COMP-heimann-sensor-htpa8x8d 3.99 (raw 4.69); Embedded profile OURS 5.10, COMP-panasonic-grid-eye-amg8833 5.01; on-sensor answers weight 0.25, OURS 8, COMP-milesight-vs351 6, sensor components 1; accuracy OURS 4, COMP-panasonic-grid-eye-amg8833 4, Melexis 6.7; noise OURS 6.4, Grid-EYE 10, MLX90642 8.9; frame rate 7 against 9; openness 5 against 8; cost 7 against 6.5.
- [S10] Project file `docs/product-research/competition/competitive-brief.md` (LIR-PR-COMPETITIVE-BRIEF), ECO-001 revision read 2026-12-15: twelve products listed, seven scored; confidence two High (MLX90641, MLX90642), five Medium, five Low; places 2 and 3 a tie 0.01 apart; without on-sensor answers OURS 6.69 against Grid-EYE 6.72; no sensor component outputs presence, count or alarm; COMP-milesight-vs351 PIR presence, detection rates up to 95% and 99%, result-only de facto; MLX90642 power 92.4 mW typ; OURS targets 5 mW power and 20 µW sleep; distributor prices USD 18.43 at 1000 and USD 28.40 at 100; no raw-output die source found; recommended positioning without accuracy, noise or parity claims.
- [S11] Project file `docs/research/datasheet-verification-2026-12-15.md`, read 2026-12-15: seven vendor datasheets checked; Grid-EYE NETD typ 0.16 K at 10 fps (centre 4 pixels), accuracy typ ±2.5 °C without conditions, sleep 0.2 mA typ, INT pin function not described; MLX90640 and MLX90642 pixel accuracy ±1.5 °C zone 1; MLX90642 NETD table average 0.08 K at 2 Hz (0.179 K at 10 fps restated), IDD 28 mA typ, sleep 2 µA typ (6.6 µW at 3.3 V); VS351 PIR presence, detection up to 95% and 99%, no frame interface; 80 to 90% VS351 figure not in its datasheet.

## Assumptions

- [A1] Office occupants and works councils object to cameras for occupancy sensing more than to low-resolution thermal sensors; judgement, not surveyed. Confirm: OEM and facility-manager interviews in S2.
- [A2] Value-scenario method: payback on year-3 gross profit only, ignoring cost of capital, price erosion, pilot NRE and the ramp; a module life of about five years is the yardstick. Judgement.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 | product-manager | First draft from the S1 files; S2 refresh pending |
| 0.2 | 2026-12-15 | product-manager | S2 refresh: competition summary from the brief, weighted totals and positioning, production accuracy WL-16, updated conditions |
| 0.3 | 2026-12-15 | product-manager | As-of date moved to 2026-12-15; Risks cite the filed RISK-009 to RISK-017 |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
| 1.1 | 2026-12-15 | product-manager | Post-G1: S2 refresh and competition summary updated to the regenerated scorecard (OURS 4.86 edge, 5.06 embedded; accuracy parity with Grid-EYE); [S3] covers WL-16 |
| 1.2 | 2026-12-15 | product-manager | S3 back-propagation: pilot quoted as 4x2 (8 tiles), USD 218.54 K (ADR-0001); production NRE unchanged under the 6 mm2 die cap (ADR-0003) |
| 1.3 | 2026-12-15 | product-manager | User decision: pilot 8x2 (16 tiles), USD 219.31 K; production die cap 16 mm2 with 5.0 mm2 planning die (ADR-0001, ADR-0003) |
| 2.0 | 2026-12-15 | gate-reviewer; change control accepted by user | Approved for G2 |
| 2.1 | 2026-12-15 | product-manager | ECO-001, from `docs/research/datasheet-verification-2026-12-15.md`: competition summary and S2 refresh updated to the revised scorecard (OURS 4.91, MLX90642 4.50 High, Grid-EYE 4.49); corrected VS351, Grid-EYE and Melexis facts; noise, accuracy and sleep-power gaps stated; RISK-014, RISK-016, RISK-017 notes; production condition 3 adds WL-06; [S11] added |
