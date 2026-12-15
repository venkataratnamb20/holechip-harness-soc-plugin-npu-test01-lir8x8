# Product ideation: LIR thermal-array sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-IDEATION | 1.0 | Approved | 2026-12-15 | product-manager |

**As of:** 2026-12-15 (current, not as-of mode); every source is dated on or before it.
**Product kind:** SoC (not an NPU). The ideation grid is the sensor-SoC grid of the skill's "Other SoCs" section; the use-case catalogue replaces the workload catalogue.

## Problem framing

Building and appliance makers want to know whether a room is occupied, how many people are in it and whether something is overheating, without a camera. A low-resolution thermopile array sees heat, not faces: the reference part in this class, Panasonic Grid-EYE, has 64 thermopile elements in an 8x8 matrix, reads out at 1 or 10 frames a second over I2C [S1], detects a human at up to 7 m and states an accuracy of ±2.5 °C [S2].

What the OEM does today: buy such a sensor, read raw or calibrated temperature frames over I2C [S1] and write presence, counting and hot-spot firmware on its own host microcontroller [A5]. That falls short in three ways: every OEM re-develops the same analytics, the host MCU has to wake for every frame, and the frame (a thermal image, however coarse) leaves the sensor [A5].

Why silicon: a sensor SoC that pairs the thermopile array with a readout, calibration and analytics engine can hand the host a calibrated frame and the answer (present, count, hot spot) on one interface, so the host sleeps and the frame need not leave the module [A5]. The thermopile pixel array itself is a MEMS structure that the Sky130 open shuttle cannot fabricate (risk RISK-008), so LIR is a two-die product: a thermopile die from a partner plus the LIR SoC [A3].

Market pull: the thermopile infrared array sensor market for industrial and consumer electronics is put at USD 564.5 M in 2025 with a 9.28% CAGR to 2032, and lists Smart Building and HVAC as an end-use [S5]; a second publisher puts thermopile array sensors at USD 0.4 B in 2025 [S6]. Both are paid-report landing pages; confidence Low to Medium.

## Jobs to be done

- (HVAC or building-automation OEM) When I design a room controller or ceiling sensor, I want a sensor that reports occupancy and head count directly, so I can switch ventilation and lighting by real use without writing thermal analytics firmware.
- (Facility manager, end user) When I plan desk and meeting-room use, I want anonymous people counts per room, so I can right-size space without installing cameras that staff object to.
- (Appliance OEM) When I build a cooktop, air conditioner or electrical cabinet, I want an early hot-spot and overheat alarm, so I can cut power or warn the user before damage.
- (Module maker) When I build a thermal sensor module, I want a readout and calibration chip that accepts a third-party thermopile die, so I can source the die from more than one supplier [A3].

## Constraints

- Profile `edge`, chosen at `/npu:init`: battery or mains-powered building and appliance nodes, microcontroller-class host.
- Pilot `open-shuttle` on Sky130 through Tiny Tapeout (owner preference). No Sky130 run is open on 2026-12-14; the next, TTSKY27a, has a submission deadline in May 2027 and estimated shipping in November 2027, both estimates [S3].
- Tiny Tapeout analog access exists but is narrow: 6 usable analog pins, EUR 40 per pin for the first 2 and EUR 100 for each further pin, analog designs at 1x2 or 2x2 tiles, and an analog path below 500 ohm and 5 pF with at most 4 mA [S4]. A microvolt-level thermopile front end for 64 pixels does not fit that envelope in a first pilot [A2], so the pilot is the digital readout, calibration, analytics and interface SoC with an external sensor and ADC (RISK-008).
- PDK Sky130, open flow only in Phase 1; a production die with an integrated low-noise front end goes to the deferred commercial track (RISK-001).
- Business model `commercial`: Value is willingness to pay per unit.
- Pilot budget cap of USD 250 K, people included [A4].
- Segments derived for this brief: smart building and HVAC occupancy; home appliances and industrial overheat; consumer gesture and touchless control; medical fever screening. The NLP defaults (LLM, speech, translation) do not apply to a thermal sensor SoC and are left out.

## Scoring

Score = Value × Feasibility × Differentiation, each rated 1–5 with the anchored rubric of the product-ideation skill [A1]. A weak criterion sinks the total, which is the intent. Feasibility scores the production product; pilot feasibility is noted in the rationale.

Decision rule: `Pursue` the best one or two ideas with no criterion below 3; `Park` ideas held back by one fixable weakness; `Drop` the rest [A1].

## Ideas

| ID | Idea | Problem | Target user | Value | Feasibility | Differentiation | Score | Decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IDEA-01 | Smart 8x8 thermal occupancy sensor module (partner thermopile die plus LIR SoC) that outputs presence, people count and a calibrated frame over I2C | OEMs re-develop presence and counting firmware and keep the host awake for every frame | HVAC and building-automation OEMs | 4 | 3 | 3 | 36 | Pursue |
| IDEA-02 | Thermal hot-spot and overheat monitor (same SoC, overheat firmware profile) for appliances and electrical cabinets | Single-point temperature probes miss local hot spots; camera-based thermal imaging is too costly | Appliance and industrial-equipment OEMs | 3 | 3 | 3 | 27 | Pursue |
| IDEA-03 | Companion analytics chip placed between an existing calibrated 8x8 sensor and the host MCU | Host MCU spends firmware effort on thermal analytics | Sensor-module makers | 2 | 5 | 2 | 20 | Drop |
| IDEA-04 | Licensable thermopile readout and calibration RTL IP for sensor makers | Sensor makers each build their own digital back end | Thermopile sensor makers | 3 | 4 | 2 | 24 | Park |
| IDEA-05 | Monolithic CMOS-MEMS thermopile array with readout on one die | Two-die modules cost more and are larger | Sensor-module makers | 4 | 1 | 4 | 16 | Drop |
| IDEA-06 | Contactless fever-screening sensor | Manual forehead thermometry is slow at entrances | Building-security and health-screening integrators | 3 | 1 | 2 | 6 | Drop |
| IDEA-07 | Thermal gesture and proximity sensor for touchless controls | Touch panels in kitchens and public spaces get dirty | Consumer-appliance OEMs | 2 | 3 | 2 | 12 | Drop |
| IDEA-08 | Doorway people-flow counter for retail and transit | Break-beam counters miss groups; cameras raise privacy objections | Retail and transit operators | 3 | 2 | 3 | 18 | Park |

## Score rationale

- IDEA-01 (Pursue): Value 4: occupancy is a named buying criterion in building and HVAC control, and the array market lists Smart Building and HVAC as an end-use [S5]; not 5 because the smart-building slice is put at only USD 40–60 M a year by 2034 [S6]. Feasibility 3: the production part needs a partner thermopile die [A3] and a low-noise front end on a commercial mixed-signal node; the Tiny Tapeout pilot proves only the digital calibration and analytics engine (RISK-008). Differentiation 3: on-sensor counting answers a buyer need that the frame-only readout of the reference part leaves to the host [S1][A5]; S2 must confirm.
- IDEA-02 (Pursue): Same SoC and calibration pipeline as IDEA-01 with a different firmware profile, so it adds a segment at little extra NRE [A1]. Value 3: clear pain for appliance and cabinet makers, narrower willingness to pay [A5]. Needs a wider calibrated range than occupancy (the reference high-gain range is 0 to 80 °C [S1]).
- IDEA-04 (Park): Feasible on the open flow and pilotable as soft IP, but Differentiation 2 because sensor makers own their calibration know-how [A5], and the state business model is `commercial`, not `ip-licensing`. Trigger to revisit: S2 finds sensor makers without a digital back end, or the owner changes the business model.
- IDEA-08 (Park): Feasibility 2 because doorway counting of fast-moving groups at 8x8 resolution is uncertain [A5]. Trigger: the IDEA-01 counting accuracy row (WL-03 in the use-case catalogue) is met on pilot data with margin.
- Dropped: IDEA-03 (an MCU already does this in firmware), IDEA-05 (MEMS cannot be made on Sky130, RISK-008), IDEA-06 (medical accuracy and regulation out of reach for an 8x8 array [A5]), IDEA-07 (crowded by other touchless sensing; weak value).

## Decision

Pursue IDEA-01 (thermal occupancy and people-count module) and IDEA-02 (overheat monitor on the same SoC); park IDEA-04 and IDEA-08. Next:

- `market-sizing` sizes two segments: smart building and HVAC occupancy (IDEA-01) and appliance and industrial overheat (IDEA-02).
- `nlp-workload-catalogue` writes a use-case catalogue: presence, people counting, calibrated temperature, overheat alarm, power and the pilot bit-exact pipeline.
- `nre-cost-model` costs the Tiny Tapeout Sky130 digital pilot and an order-of-magnitude production module.
- `mrd-writer` cites IDEA-01 and IDEA-02 as evidence; `business-case` uses the problem framing above.

## MVP scope

IDEA-01 and IDEA-02 share one scaled-down first product. Market reference: Panasonic Grid-EYE (AMG8833) [S1][S2]; S2 adds the others (for example Melexis MLX90640, Omron D6T, Heimann HTPA) as COMP- rows.

| Aspect | Market reference | MVP | Scale | Why |
| --- | --- | --- | --- | --- |
| Pixel array | Grid-EYE: 64 thermopile elements, 8x8 [S1] | 8x8 array kept, on an external partner die [A3] | Kept in count; moved off-chip | MEMS cannot be made on Sky130 (RISK-008) [A2] |
| Analog front end and ADC | Grid-EYE: integrated, digital readout over I2C [S1] | Pilot: external ADC over SPI; production: on-chip front end on the commercial track [A2] | Removed from the pilot die | Tiny Tapeout analog path is limited to 500 ohm, 5 pF, 4 mA and 6 pins [S4] |
| Frame rate | Grid-EYE: 1 or 10 frames/s [S1] | 10 frames/s processed on-chip [A2] | Kept | Counting moving people needs the faster rate [A2] |
| Temperature accuracy | Grid-EYE: ±2.5 °C [S2] | ±3 °C after calibration in the pilot [A2] | Relaxed | Pilot accuracy depends on the external sensor and ADC, not on LIR silicon [A2] |
| Host interface | Grid-EYE: I2C [S1] | I2C target plus an interrupt pin [A2] | Kept | Drop-in for existing host designs [A2] |
| On-sensor analytics | Grid-EYE: temperature frame readout [S1] | Presence, people count and hot-spot flag on-chip [A2] | Added | The differentiating job (IDEA-01, IDEA-02) [A5] |

## Sources

- [S1] Panasonic Industry Europe, "Grid-EYE infrared array sensor" product page, retrieved 2026-12-14: 64 thermopile elements in an 8x8 matrix; 1 Hz or 10 Hz frame rate; digital readout over I2C; 3.3 V or 5 V; object temperature range -20 to 100 °C (low gain) and 0 to 80 °C (high gain). https://industry.panasonic.eu/products/components/sensors/ir-thermophile-array-sensor-grid-eye
- [S2] Adafruit, "AMG8833 IR Thermal Camera Breakout" product 3538, retrieved 2026-12-14: 0 to 80 °C, accuracy ±2.5 °C, human detection up to 7 m, maximum 10 Hz, I2C only, USD 44.95 single unit. https://www.adafruit.com/product/3538
- [S3] Tiny Tapeout, shuttle runs page, retrieved 2026-12-14: no TTSKY run open; TTSKY27a submission deadline May 2027, estimated shipping November 2027; "The dates are estimates and may change." https://www.tinytapeout.com/runs
- [S4] Tiny Tapeout, analog specifications page, retrieved 2026-12-14: 6 usable analog pins; EUR 40 per pin for the first 2, EUR 100 per further pin; analog designs 1x2 or 2x2 tiles, minimum EUR 140 (EUR 70 per tile); analog path below 500 ohm and 5 pF, maximum 4 mA; optional 3.3 V analog rail. https://tinytapeout.com/specs/analog/
- [S5] pmarketresearch, "Worldwide industrial use and consumer electronics thermopile infrared array sensors market research", updated 2026-06-12, retrieved 2026-12-14: USD 564.5 M in 2025, USD 1.05 B by 2032, CAGR 9.28%; applications include Smart Building and HVAC; standard thermopile array packages USD 2 to 15. https://pmarketresearch.com/worldwide-industrial-use-and-consumer-electronics-thermopile-infrared-array-sensors-market-research/
- [S6] MarketIntelo, "Thermopile Array Sensors Market Research Report 2034", last updated 2026-06-12, retrieved 2026-12-14: USD 0.4 B in 2025, USD 0.8 B by 2034, CAGR 7.8%; smart building management opportunity USD 40–60 M and medical diagnostics USD 50–80 M by 2034. https://marketintelo.com/report/thermopile-array-sensors-market

## Assumptions

- [A1] Scoring method of this file: product of three 1–5 ratings, decision rule as stated under Scoring; ratings are the product manager's judgement against the skill rubric. Confirm: product owner.
- [A2] MVP and pilot scope chosen by the product manager: the pilot die holds the digital readout, calibration, analytics and I2C interface; sensor and ADC are external; 10 frames/s and ±3 °C are use-case needs (see the use-case catalogue), not competitor-derived. Confirm: product owner and chief architect.
- [A3] A thermopile array die (bare die or raw-output package) can be bought from a partner for the production module and for the pilot test board; not verified with any supplier. Confirm: product manager in S2 (supplier survey).
- [A4] Pilot budget cap of USD 250 K including people; placeholder set by the product manager because the brief gives none. Confirm: product owner.
- [A5] Judgement from the reference product pages and the brief: today's 8x8 sensors deliver temperature frames and leave presence, counting and hot-spot analytics to the host; S2 replaces this with COMP- evidence.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 | product-manager | First draft: eight ideas scored; IDEA-01 and IDEA-02 pursued; MVP scope against Grid-EYE |
| 0.2 | 2026-12-15 | product-manager | As-of date moved to 2026-12-15 (G1 review fix); sources unchanged |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
