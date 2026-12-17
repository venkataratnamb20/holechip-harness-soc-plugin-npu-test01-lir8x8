# Market requirements document: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-MRD | 1.1 | Draft | 2026-12-15 | product-manager |

**As of:** 2026-12-15 (current). **Stage:** S2 refinement done (differentiators agreed from the scorecard); G1 froze this file. Revised under ECO-001 from the vendor datasheets read on 2026-12-15 [S8]; MR IDs and priorities unchanged.

## Product vision

LIR is a thermal sensor SoC that turns an 8x8 thermopile array into answers: whether a room is occupied, how many people are in it, and whether something is overheating, delivered over a plain I2C interface so the host never has to run thermal analytics or see a thermal image unless it asks for one. The first silicon is a digital pilot of the readout, calibration and analytics engine on Sky130 through Tiny Tapeout, with the sensor and ADC off-chip; the product is a two-die module (partner thermopile die plus LIR SoC) for building, HVAC and appliance OEMs (IDEA-01, IDEA-02).

## Target segments and personas

| Segment | Ideas | Persona | Buying criteria |
| --- | --- | --- | --- |
| Smart building and HVAC | IDEA-01 | Product manager at an HVAC or building-automation OEM designing a ceiling sensor or room controller | Reliable presence and count, no camera, low host effort, module price, battery life |
| Appliance and cabinet | IDEA-02 | Hardware lead at an appliance or switchgear OEM adding overheat protection | Early, reliable hot-spot alarm with few false alarms, simple integration, price |

## Use cases

- Switch ventilation and lighting by real occupancy, including still, seated people: WL-01, WL-02.
- Count people per meeting room or desk zone for space planning: WL-03, WL-04.
- Read a calibrated thermal frame for commissioning or custom analytics: WL-05, WL-06, WL-12.
- Raise an overheat or hot-spot alarm on a cooktop, air conditioner or electrical cabinet: WL-07, WL-08.
- Run on a small battery with duty cycling: WL-10, WL-11.
- Optional touchless swipe control on an appliance: WL-09.

## Market requirements

| ID | Need | Segment | Priority | Evidence |
| --- | --- | --- | --- | --- |
| MR-001 | Tell me whether a room is occupied, including by a still seated person, without my host running detection firmware | Smart building and HVAC | Must | IDEA-01, WL-01, WL-02 |
| MR-002 | Tell me how many people are in a room or zone, at the accuracy space planning needs | Smart building and HVAC | Must | IDEA-01, WL-03, WL-04 |
| MR-003 | Give me calibrated per-pixel temperatures when I ask, for commissioning and my own analytics | Both | Must | WL-05, WL-16, [S1] |
| MR-004 | Alarm me quickly when a local hot spot appears, with very few false alarms | Appliance and cabinet | Must | IDEA-02, WL-07, WL-08 |
| MR-005 | Connect like the 8x8 sensors I already use: I2C plus an interrupt pin, with frames and results read in a few milliseconds | Both | Must | WL-12, [S1] |
| MR-006 | Cost no more per module than the 8x8 thermal sensors I buy today | Both | Must | [S3], [S6], COMP-panasonic-grid-eye-amg8833, COMP-melexis-mlx90640 |
| MR-007 | Let me keep the thermal image inside the sensor and read only results, so the installation is not a camera | Smart building and HVAC | Should | IDEA-01 |
| MR-008 | Run on a small battery in a duty-cycled ceiling node | Smart building and HVAC | Should | WL-10, WL-11 |
| MR-009 | Detect people at room scale despite the coarse resolution, so the noise floor must not hide a seated person | Smart building and HVAC | Should | WL-06, COMP-heimann-sensor-htpa8x8d, COMP-melexis-mlx90642 |
| MR-010 | Let me set thresholds, zones and alarm levels from my host without new firmware in the sensor | Both | Should | IDEA-01, IDEA-02 |
| MR-011 | Offer wide and narrow field-of-view variants for ceiling and wall mounting | Both | Should | [S1] |
| MR-012 | Let me source the module from more than one die supplier over the product life (S2 found no raw-output die source; kept as Could, unconfirmed) | Both | Could | IDEA-01, [S6] |
| MR-013 | Recognise a left or right hand swipe for touchless appliance control | Appliance and cabinet | Could | WL-09 |
| MR-014 | Match the temperature accuracy of the 8x8 sensor my host already uses, so swapping parts does not degrade my product | Both | Must | WL-16, COMP-panasonic-grid-eye-amg8833 |
| MR-015 | Show me presence and count accuracy measured on a published test set, since today's on-device counters only claim a range | Smart building and HVAC | Should | WL-01, WL-03, COMP-milesight-vs351 |
| MR-016 | Give me a host driver and example code I can drop into my firmware, as the open libraries of today's sensors do | Both | Should | COMP-melexis-mlx90640, COMP-panasonic-grid-eye-amg8833 |
| MR-017 | Offer a faster frame-readout option for fast-moving scenes | Both | Could | WL-04, COMP-eps-global-paf9701c1, COMP-melexis-mlx90640 |

## Differentiators

Agreed in S2 from the scorecard [S7] and the competitive brief [S6]; revised under ECO-001 after the vendor datasheets were read [S8]. Bullets on axes outside the scorecard, or with parity only, are labelled.

- **On-sensor answers in a sensor component (scorecard lead).** LIR reports presence, people count and overheat alarms on the sensor; it scores 8 against 6 for COMP-milesight-vs351, a finished node, and 1 for every sensor component (COMP-panasonic-grid-eye-amg8833, COMP-melexis-mlx90640, COMP-melexis-mlx90642, COMP-heimann-sensor-htpa8x8d, COMP-omron-d6t-44l-06, COMP-eps-global-paf9701c1), a lead of 2 and 7 points on the 0.25-weight criterion [S7]. It carries the lead in the weighted totals: OURS 4.91 adjusted against 4.50 for COMP-melexis-mlx90642 and 4.49 for COMP-panasonic-grid-eye-amg8833 [S7]. The lead holds for sensor components: none of the component datasheets read documents a presence, count or alarm output [S8]. Caveats: COMP-milesight-vs351 is a finished node that already does PIR-based presence and states detection rates of "up to" 95% (multiple people) and "up to" 99% (single person) [S6][S8]; the Grid-EYE package has an INT pin whose function its datasheet does not describe, so its score of 1 assumes a plain data-ready or no function until confirmed [S8]. Evidence: MR-001, MR-002, MR-004, WL-01, WL-03, WL-07. Condition: S3 must back WL-01 and WL-03 with a recorded test set (MR-015), because OURS is a Low-confidence target and the VS351 already publishes rates [S7].
- **A result-only I2C sensor component (scorecard lead on the rubric, thin evidence).** LIR can be configured so that only presence, count and alarm results leave the part over I2C and the thermal frame stays inside (MR-007). No sensor component documents a mode that keeps frames inside the part; they score 0 against OURS 8 [S7][S8]. COMP-milesight-vs351 scores 5 but is result-only de facto: it reports counts over LoRaWAN and lists no frame-readout interface, although its datasheet never names such a mode [S6][S8]. The lead therefore holds only against sensor components; against the VS351 node it is closer to parity [S6]. Claim it as "a result-only I2C sensor component", never as "no competitor has a result-only mode". Evidence: MR-007, COMP-milesight-vs351.
- **Open, auditable answer pipeline (non-scorecard axis: openness of the on-sensor logic).** No competitor publishes its presence or counting logic: COMP-milesight-vs351 is closed and the sensor components output temperatures only [S6]. LIR's calibration and analytics RTL is built in the open flow from Apache-2.0 Tiny Tapeout templates [S5]. On the scorecard's broader "Openness and ecosystem" criterion LIR trails COMP-melexis-mlx90640 by 3 points (5 against 8) because it has no driver ecosystem yet [S7]; MR-016 closes that gap.
- **Price below the 8x8 reference (non-scorecard axis: price; parity on the scorecard).** The USD 12 module ASP target [A2] sits below distributor prices of USD 18.43 at 1000 for COMP-panasonic-grid-eye-amg8833 and USD 28.40 at 100 for COMP-melexis-mlx90640 [S6]; the cost score is 7 against 6.5, parity within the band [S7]. A hypothesis for the business case until the production unit cost is quoted.
- **Dropped in S2:** die-agnostic supply (MR-012): the competitor search found no raw-output thermopile die source, so this is no longer claimed [S6].

Agreed by product-manager on 2026-12-15 from docs/product-research/competition/competitive-brief.md.

## MVP scope

The first product is scaled down from the market reference, Panasonic Grid-EYE (AMG8833) [S1][S2]; S2 adds further COMP- references. Pilot values below apply to the Tiny Tapeout pilot; production values are set in S3.

| Aspect | Market reference | MVP | Scale | Why |
| --- | --- | --- | --- | --- |
| Pixel array | Grid-EYE: 64 thermopile elements, 8x8 [S1] | 8x8 kept, on an external partner die [A1] | Kept in count; moved off-chip | MEMS cannot be made on Sky130 (RISK-008) |
| Noise | COMP-panasonic-grid-eye-amg8833: NETD typ 0.16 K at 10 frames/s, 4 centre pixels [S8]; COMP-heimann-sensor-htpa8x8d 0.316 K restated, estimated [S6] | Production 0.25 K at 10 frames/s (WL-06); none in the pilot | Pilot removed; production relaxed against the 8x8 reference Grid-EYE, ahead of HTPA8x8d | No front end on the pilot die; WL-06 was set from the detection job, not from competitors, and trails Grid-EYE and the 0.179 K restated for COMP-melexis-mlx90642 (32x24) [S6][S8]; no noise leadership is claimed |
| Analog front end and ADC | Grid-EYE: integrated, digital readout over I2C [S1] | Pilot: external ADC over SPI; production: on-chip front end [A1] | Removed from the pilot die | Tiny Tapeout analog path is limited to 500 ohm, 5 pF, 4 mA and 6 pins [S4] |
| Frame rate | Grid-EYE: 1 or 10 frames/s [S1] | 10 frames/s on-chip (WL-04) | Kept | Counting moving people needs it (WL-04) |
| Temperature accuracy | Grid-EYE: typ ±2.5 °C, high gain, no conditions stated [S2][S8] | Pilot ±3 °C (WL-05); production ±2.5 °C limit over 0 to 80 °C (WL-16) | Pilot relaxed; production limit equal to the reference's typical value | Pilot accuracy is set by the external sensor and ADC [A1]; a limit and a typical value are different claims, so parity with Grid-EYE is not claimed without a measured comparison (MR-014) [S6] |
| Temperature range | Grid-EYE: 0 to 80 °C high gain, -20 to 100 °C low gain [S1] | 0 to 100 °C calibrated (WL-05) | Kept within the low-gain span | Overheat use case (IDEA-02) |
| Host interface | Grid-EYE: I2C [S1] | I2C target plus interrupt (WL-12) | Kept | Drop-in for host designs (MR-005) |
| On-sensor analytics | Grid-EYE: temperature frame readout [S1] | Presence, count and hot-spot flag (WL-01, WL-03, WL-07) | Added | The differentiating job (IDEA-01, IDEA-02) |
| Module price | Thermopile array packages USD 2 to 15 [S3] | USD 12 ASP target [A2] | Within the range | MR-006 |

## Constraints

- Pilot: Sky130 open shuttle through Tiny Tapeout TTSKY27a (shuttle `tinytapeout-sky130`), digital only, a 3x2 tile block estimated in `LIR-PR-NRE-COST-MODEL`; sensor, front end, ADC and calibration flash are off-chip on a carrier board (RISK-007, RISK-008). The pilot proves the pipeline bit-exact (WL-14, WL-15), not production NETD or power.
- Production: commercial mixed-signal node with an on-chip front end and ADC, packaged with a partner thermopile die; deferred commercial track (RISK-001).
- Business model commercial; automotive off, so no ASIL or AEC-Q100 needs.

## Out of scope

- Fever screening and other medical uses (IDEA-06, dropped).
- A monolithic MEMS-plus-readout die (IDEA-05, dropped).
- Resolutions above 8x8 [S1] and imaging-grade thermal cameras.
- Automotive cabin sensing (automotive off).

## Questions for S2

Answered on 2026-12-15 from the competitive brief [S6]:

- On-sensor presence or counting: no sensor component offers it; only the finished node COMP-milesight-vs351 counts on device, with PIR presence and detection rates of up to 95% (multiple people) and up to 99% (single person); the earlier 80 to 90% figure is not in its datasheet [S6][S8]. Closed: differentiator 1 stands for sensor components (Grid-EYE INT pin function open).
- Volume prices: USD 18.43 at 1000 (COMP-panasonic-grid-eye-amg8833) and USD 28.40 at 100 (COMP-melexis-mlx90640) [S6]; the USD 12 ASP [A2] is below both. The USD 2 to 15 range [S3] is a market-report figure for array packages in general, not 8x8 distributor prices. Open for S3: production unit-cost quote.
- Raw-output die sources: none found [S6]. Open: MR-012 stays Could and unconfirmed; pilot carrier-board sensor source is a G2 condition in `LIR-PR-BUSINESS-CASE`.
- Accuracy, NETD and power (corrected under ECO-001 [S8]): pixel accuracy ±1.5 °C in zone 1 for COMP-melexis-mlx90640 and COMP-melexis-mlx90642 (the ±1 °C headline is frame accuracy), typ ±2.5 °C for the 8x8 reference; NETD at 10 frames/s 0.16 K typ for COMP-panasonic-grid-eye-amg8833 (centre pixels), 0.179 K restated for COMP-melexis-mlx90642 (32x24) and 0.316 K for COMP-heimann-sensor-htpa8x8d; power 13 mW derived for COMP-heimann-sensor-htpa8x8d including the die; sleep 2 µA typ for COMP-melexis-mlx90642, below the WL-11 target, so sleep power is not a differentiator [S6][S8]. Production accuracy moved to WL-16; WL-06 and WL-10 kept as targets that trail the best competitors on noise.
- Result-only privacy mode: no sensor component documents one; COMP-milesight-vs351 is result-only de facto by its interfaces [S6][S8]. Differentiator 2 reworded accordingly.

## Sources

- [S1] Panasonic Industry Europe, "Grid-EYE infrared array sensor" product page, retrieved 2026-12-14: 64 thermopile elements in an 8x8 matrix; 1 Hz or 10 Hz; digital readout over I2C; 3.3 V or 5 V; fields of view about 35.6°, 60° and 90°; object range -20 to 100 °C (low gain) and 0 to 80 °C (high gain). https://industry.panasonic.eu/products/components/sensors/ir-thermophile-array-sensor-grid-eye
- [S2] Adafruit, "AMG8833 IR Thermal Camera Breakout" product 3538, retrieved 2026-12-14: accuracy ±2.5 °C, human detection up to 7 m, maximum 10 Hz, I2C only. https://www.adafruit.com/product/3538
- [S3] pmarketresearch, "Worldwide industrial use and consumer electronics thermopile infrared array sensors market research", updated 2026-06-12, retrieved 2026-12-14: standard thermopile array packages USD 2 to 15. https://pmarketresearch.com/worldwide-industrial-use-and-consumer-electronics-thermopile-infrared-array-sensors-market-research/
- [S4] Tiny Tapeout, analog specifications page, retrieved 2026-12-14: 6 usable analog pins; analog path below 500 ohm and 5 pF, at most 4 mA. https://tinytapeout.com/specs/analog/
- [S5] Tiny Tapeout FAQ, retrieved 2026-12-14 (research note `docs/research/shuttles-2026-12-14.md`): templates Apache-2.0 by default. https://tinytapeout.com/faq/
- [S6] Project file `docs/product-research/competition/competitive-brief.md` (LIR-PR-COMPETITIVE-BRIEF), ECO-001 revision read 2026-12-15: no sensor component outputs presence, count or alarm; COMP-milesight-vs351 has PIR presence and detection rates up to 95% (multiple) and 99% (single), result-only de facto; differentiator 2 to be worded "a result-only I2C component"; prices USD 18.43 at 1000 (BM-04) and USD 28.40 at 100 (BM-09); NETD at 10 frames/s 0.16 K Grid-EYE (BM-22), 0.179 K MLX90642 (BM-10), 0.316 K HTPA8x8d (BM-05); accuracy typ ±2.5 °C Grid-EYE (BM-02), ±1.5 °C pixel Melexis; no raw-output die source found.
- [S7] Project file `docs/product-research/competition/scorecard.md` (LIR-PR-SCORECARD), ECO-001 revision read 2026-12-15: on-sensor answers OURS 8, COMP-milesight-vs351 6, sensor components 1; privacy OURS 8, COMP-milesight-vs351 5, sensor components 0; openness OURS 5, COMP-melexis-mlx90640 8; cost OURS 7, COMP-panasonic-grid-eye-amg8833 6.5; adjusted totals OURS 4.91 (raw 7.02, Low), COMP-melexis-mlx90642 4.50 (High), COMP-panasonic-grid-eye-amg8833 4.49 (Medium), COMP-milesight-vs351 4.31.
- [S8] Project file `docs/research/datasheet-verification-2026-12-15.md`, read 2026-12-15: seven vendor datasheets checked; Grid-EYE NETD typ 0.16 K at 10 fps (centre 4 pixels), accuracy typ ±2.5 °C, INT pin function not described; MLX90642 NETD table average 0.08 K at 2 Hz, sleep 2 µA typ; Melexis pixel accuracy ±1.5 °C zone 1; VS351 PIR presence, detection "up to" 95% and 99%, no frame interface; no component documents presence, count or a result-only mode.

## Assumptions

- [A1] Pilot scope chosen by the product manager: digital readout, calibration, analytics and I2C on the pilot die; sensor and ADC external; pilot accuracy relaxed to ±3 °C. Confirm: product owner and chief architect.
- [A2] Production module ASP USD 12, from `LIR-PR-MARKET-SIZING` (its A3). Confirm: S2 competitor prices.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 | product-manager | First draft: 13 market requirements, four hypothesis differentiators, MVP scope against Grid-EYE |
| 0.2 | 2026-12-15 | product-manager | S2 refinement: differentiators agreed from the scorecard (two scorecard leads, two labelled non-scorecard axes, die-agnostic supply dropped); MR-014 to MR-017 added; MR-003, MR-006, MR-009, MR-012 evidence updated; production accuracy WL-16 and noise row in MVP scope; S2 questions answered |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
| 1.1 | 2026-12-15 | product-manager | ECO-001, from `docs/research/datasheet-verification-2026-12-15.md`: stale totals replaced with the revised scorecard (OURS 4.91, MLX90642 4.50, Grid-EYE 4.49); differentiator 1 limited to sensor components with VS351 PIR and Grid-EYE INT caveats; differentiator 2 reworded to "a result-only I2C sensor component"; MVP noise and accuracy rows and S2 answers corrected; [S8] added; MR IDs unchanged |
