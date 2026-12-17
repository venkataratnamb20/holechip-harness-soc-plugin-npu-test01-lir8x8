# Datasheet verification of the frozen competitor figures (7 vendor PDFs)

Researched 2026-12-15 for lir (stage S4). Nothing under `docs/product-research/**` was edited; every "would change" entry below is a proposal for an ECO.

Short names for frozen files: CT = `competition/competitors.md`, BM = `competition/benchmarks.md`, SC = `competition/scorecard.md`, CB = `competition/competitive-brief.md`, TS = `requirements/target-spec-sheet.md`. Line numbers are those of the frozen files read on 2026-12-15.

## Question

Do the figures frozen at G2 (resolution, NETD with its conditions, accuracy and range, temperature range, frame rate, FOV, interface and I2C addresses, pixel output format, supply, package) match the vendor PDFs now cached in `sources-cache/`? Does any part document an on-sensor presence or count output, or a result-only mode (MRD differentiators 1 and 2)? Is ADR-0002's Grid-EYE alternate address 0x68 and pixel format right?

## Findings

Headlines (details in the table):

1. **Grid-EYE NETD exists and beats the OURS target.** The Panasonic datasheet states NETD typ 0.16 K at 10 fps and 0.05 K at 1 fps, from the 4 centre pixels [S1] p2. CT, BM and SC said "not published" (neutral score 5). OURS targets 0.25 K at 10 fps (SPEC-009), so TS section 1 line 22, "measurement parity with the 8x8 reference", is wrong for noise.
2. **Grid-EYE accuracy is "Typ. ±2.5 °C"** (high gain), not a limit [S1] p2. SPEC-008 states ±2.5 °C as a limit and calls it parity; that compares a typical with a maximum. No test conditions are given.
3. **ADR-0002 is confirmed for the address:** AD_SELECT to GND gives 7-bit 1101000 = 0x68, to VDD gives 1101001 = 0x69 [S1] p4. Pixel LSB 0.25 °C is confirmed [S1] p2. The datasheet does NOT state "12-bit", the 0x80 pixel register or the byte order; the register map is not in this document. Those stay unconfirmed (open question 1).
4. **Grid-EYE sleep current is 0.2 mA typ** [S1] p2 (0.66 mW at 3.3 V, die included), and **MLX90642 sleep is 2 µA typ, 5 µA max** [S5] p11-12 (6.6 µW typ). BM and SC said no competitor sleep figure exists. MLX90642 sleep power is below the OURS 20 µW target (the two are not like for like: OURS keeps state in sleep).
5. **MLX90640 "NETD 0.1 K" is the best-case headline.** Table 14 gives average 0.14 K (BAA, 110° FOV) and 0.25 K (BAB, 55° FOV) at 1 Hz, minimum 0.1 K [S3] p51. **MLX90642 "65 mK" is also a headline;** Table 21 gives 0.08 K (BCA) and 0.11 K (BCB) average at 2 Hz, minimum 0.06 / 0.10 K [S5] p20. The MLX90641 headline is 0.1 K at 4 Hz but Table 12 gives 1 Hz only: 0.07 / 0.15 K average [S4] p45.
6. **MLX90640 "±1 °C" is frame (mean) accuracy.** Pixel absolute accuracy is frame accuracy plus non-uniformity, ±1.5 °C in zone 1 at best (BAA), valid only for settled isothermal conditions with the object filling the FOV, Ta 0 to 50 °C, To 0 to 100 °C [S3] p47. SC scored it 10 against Grid-EYE's typical ±2.5 on mixed bases. MLX90642 (previously "not read", neutral) has the same ±1 ±0.5 = ±1.5 °C zone-1 figure [S5] p19 (To 0 to 75 °C region).
7. **Omron D6T-44L-06 accuracy was mis-copied.** The brochure gives ±1.5 °C max for Tx/Ta of 25/25, 45/25 and 45/45 °C, and ±3.0 °C max only for Tx 25 °C, Ta 45 °C [S6] p2. CT/BM-11 gave ±3.0 °C at Tx 45 / Ta 45. It also states NETD 0.14 °C (rate not stated), object range 5 to 50 °C, ambient 0 to 50 °C [S6] p2. The document is a 2-page May 2013 brochure and does not cover D6T-32L-01A.
8. **Milesight VS351:** the datasheet states detection rate "up to 99%" (single person) and "up to 95%" (multiple people) [S7] p2. The frozen "80 to 90%, 2.7 m, 1.7 m, 25 °C" is not in this datasheet (it presumably came from the product page, which was not re-read). Presence detection is by a **PIR sensor** combined with a thermopile; "radar" in CT line 30 is not supported [S7] p1-2. The "1000 timestamped records" figure is not stated. No frame-readout interface is listed.
9. **Heimann HTPA8x8d** (mirror, Rev.03 of 15.02.2016): NETD 100 mK at 1 Hz "(estimated)", 3.3 ±0.3 V, 4 ±0.5 mA, 7 to 800 Hz, TO46, 16-bit ADC, EEPROM all confirmed [S2] p1. FOV conflicts: this overview says 20° (calculated) for L2.1 TO46 and 20 to 6° for TO39 optics; CT says 47 x 47 / 23 x 23° from a 2021 distributor table (frozen CT, not re-read). Unresolved, the conflict stays.
10. **On-sensor presence, count, alarm or result-only mode (differentiators 1 and 2):** none found in the Panasonic, Heimann, MLX90640, MLX90641, MLX90642 or Omron D6T documents. MLX90641 and MLX90642 have only SDA, VDD, GND, SCL pins [S4] p8, [S5] p4; every mode still produces a frame read by the host. Caveats: (a) the Grid-EYE package has an **INT pin** and an external pull-up on it [S1] p3-4 whose function this datasheet does not describe, and the datasheet tells readers to ask the factory for the current specification; (b) the VS351 has PIR-based presence detection and, by its documented interfaces (LoRaWAN, NFC, USB power), exposes no frame, so it is result-only de facto although the datasheet never says "result-only mode" [S7] p1-2. Differentiator 1 holds for sensor components (subject to (a)); differentiator 2 is weaker than written ("no competitor documents a mode that keeps frames inside the part").
11. **Not checked (no datasheet cached):** HTPA16x16d, HTPA32x32d, PAF9701C1, Terabee, D6T-32L-01A. Their rows are unchanged and stay Low.

### Verification table

Verdicts: C = confirmed, X = corrected, N = newly found (value was `n/a` or absent). "Effect" is on the frozen SC scorecard; scores recomputed only with the frozen formulas of SC [A5]-[A7], see [A6] here.

| COMP- row | Field | Frozen value | Datasheet value (page) | Verdict | Frozen doc and line that would change | Effect on scorecard |
| --- | --- | --- | --- | --- | --- | --- |
| panasonic-grid-eye-amg8833 | Resolution | 8x8 | 64 pixels, 8 x 8 [S1] p1 | C | none | none |
| panasonic-grid-eye-amg8833 | Accuracy, high gain | ±2.5 °C | Typ. ±2.5 °C, no conditions given [S1] p2 | C (is typ, not max) | CT 20; BM-02 line 33; TS SPEC-008 line 61 and section 7 line 175; CB line 46 | SC accuracy cell stays 4 on frozen method; "parity" wording changes |
| panasonic-grid-eye-amg8833 | Accuracy, low gain; object range | not in row | Typ. ±3.0 °C; -20 to 100 °C [S1] p1-2 | N | CT 20 | none |
| panasonic-grid-eye-amg8833 | Object range, high gain | 0 to 80 °C | 0 to 80 °C [S1] p1 | C | none | none |
| panasonic-grid-eye-amg8833 | Operating ambient | not in row | High gain 0 to 80 °C; low gain -20 to 80 °C [S1] p1 | N | CT 20; TS SPEC-033 line 86 (-20 to 85 °C, wider than the high-gain part) | none |
| panasonic-grid-eye-amg8833 | NETD | n/a | Typ. 0.16 K at 10 fps, 0.05 K at 1 fps; centre 4 pixels [S1] p2 | N | CT 20 and line 33 gap text; BM Not comparable line 60 (add a row); SC noise cell line 23 and basis line 37; CB lines 45, 59, 74; TS lines 22, 176 | Noise 5 (neutral) becomes about 9.1 at 0.145 K best [A6]: raw +0.49, Grid-EYE adjusted 3.98 to about 4.39, passing MLX90642 for 2nd place. OURS noise 5.8 trails Grid-EYE by about 3 points |
| panasonic-grid-eye-amg8833 | Frame rate | 1 or 10 frames/s | Typ. 1 fps or 10 fps [S1] p2 | C | none | none |
| panasonic-grid-eye-amg8833 | FOV | 60° | Typ. 60° horizontal and 60° vertical [S1] p3 | C | none | none |
| panasonic-grid-eye-amg8833 | Interface | I2C | I2C [S1] p2 | C | none | none |
| panasonic-grid-eye-amg8833 | I2C addresses (ADR-0002 [A2]) | 0x69 / 0x68 | 1101000 = 0x68 with AD_SELECT to GND; 1101001 = 0x69 with AD_SELECT to VDD; 2 addresses [S1] p2, p4 | C | none (ADR-0002 line 35 and interfaces.md lines 17-18 are right; their "to be confirmed" notes close) | none |
| panasonic-grid-eye-amg8833 | Pixel LSB | 0.25 °C | Temperature output resolution 0.25 °C [S1] p2 | C | none | none |
| panasonic-grid-eye-amg8833 | Pixel width 12-bit, frame at register 0x80, byte order | 12-bit; 0x80 (ADR-0002 line 111, line 46) | not stated; the document has no register map [S1] | not confirmable | ADR-0002 line 111; interfaces.md lines 50, 89, 108; TS OI-03 line 190, SPEC-021 line 74, SPEC-044 line 97 | none; keep RISK-017 open for this item |
| panasonic-grid-eye-amg8833 | Supply voltage | 3.3 V | 3.3 V ±0.3 V (AMG8833/8834) or 5.0 V ±0.5 V (AMG8853/8854) [S1] p1 | C (plus 5 V variants N) | CT 20 (note variants) | none |
| panasonic-grid-eye-amg8833 | Supply current | 4.5 mA (SparkFun breakout) | Typ. 4.5 mA normal mode, frame rate not stated [S1] p2 | C (now vendor-sourced) | CT 20; BM-03 line 34, [A2] line 82 | none |
| panasonic-grid-eye-amg8833 | Sleep current | none ("no competitor figure") | Typ. 0.2 mA sleep mode (output and reading not possible) [S1] p2 | N | BM line 58, BM-20 context; SC [A6] line 140; CB line 62 | Not a scored criterion; 0.66 mW at 3.3 V against OURS 0.02 mW. Adds a power lead for OURS (conditions differ) |
| panasonic-grid-eye-amg8833 | Package | 11.6 x 8 x 4.3 mm | 11.6 and 8.0 mm outline; heights 4.3 and 5.3 mm both drawn [S1] p3 | C (height ambiguous) | CT 20; TS SPEC-038 line 91 | none |
| panasonic-grid-eye-amg8833 | INT pin, on-sensor outputs | "temperature only" | INT terminal exists; function not described; output mode listed as "Temperature output" [S1] p2-3 | N (caveat) | CT line 45 and CB line 14 wording; SC row line 21 | none now; the "1" score rests on the INT pin being a plain data-ready or none, to confirm |
| panasonic-grid-eye-amg8833 | Datasheet date | "28.05.2024 exists but was not read" | Characteristics dated 10-Feb-23; legal pages 10-May-24 [S1] p2, p6 | X | CT line 40 | none |
| heimann-sensor-htpa8x8d | Resolution, ADC, calibration store | 8x8; 16-bit ADC; EEPROM | same [S2] p1 | C | none | none |
| heimann-sensor-htpa8x8d | NETD | 100 mK at 1 Hz (estimated) | NETD (estimated) 100 mK at 1 Hz [S2] p1 | C | none | none (BM-05 stays Low) |
| heimann-sensor-htpa8x8d | Supply | 3.3 ±0.3 V; 4 ±0.5 mA | same [S2] p1 | C | none | none |
| heimann-sensor-htpa8x8d | Frame rate | up to 89 to 800 Hz | 7 to 800 Hz; 89 Hz at highest resolution [S2] p1 | C (lower bound 7 Hz N) | CT 21 | none |
| heimann-sensor-htpa8x8d | FOV | 47 x 47° or 23 x 23° | 20° (calculated) for L2.1 TO46; 20 to 6° (calculated) for L2.1 to L7.0 TO39 [S2] p1 | X (conflict with the 2021 distributor table) | CT 21 and line 38 | none |
| heimann-sensor-htpa8x8d | Object and ambient range | not in row | Object -20 to >1000 °C; ambient -20 to 85 °C [S2] p1 | N | CT 21 | none |
| heimann-sensor-htpa8x8d | Package, pins | TO-46 | TO46, 4 pins (SDA, clock, 3.3 V, GND) [S2] p1 | C | none | none |
| heimann-sensor-htpa8x8d | Accuracy | n/a | not stated [S2] | C | none | none (neutral stays) |
| heimann-sensor-htpa8x8d | Document date | "undated" | Rev.03, 15.02.2016 [S2] p1 | X | CT line 55 [S4]; BM line 68 [S4]; SC line 50 | none |
| melexis-mlx90640 | Resolution, package | 32x24; TO-39 | 768 pixels; 4-lead TO39, 9.3 mm dia [S3] p1, p56 | C | none | none |
| melexis-mlx90640 | NETD | 0.1 K RMS at 1 Hz | Feature list 0.1 K RMS at 1 Hz; Table 14 at 1 Hz: BAA average 0.14, min 0.1, sd 0.05; BAB average 0.25, min 0.2 K; To = Ta = 25 °C [S3] p1, p50-51 | X (headline is the best-case minimum) | CT 24; BM-07 line 38, [A3] line 83; SC noise cell line 23 | 0.1 K x sqrt(10) = 0.316 K becomes 0.14 x sqrt(10) = 0.443 K (BAA) or 0.79 K (BAB) [A3 of BM]. Score 4.6 falls to about 3.3 (BAA); OURS 5.8 unchanged |
| melexis-mlx90640 | Accuracy | typ ±1 °C | Frame accuracy ±1 °C; pixel absolute = frame + non-uniformity, e.g. ±1 ±0.5 = ±1.5 °C zone 1 (BAA); BAB zone 1 ±1, zone 2 ±2; Ta 0 to 50 °C, To 0 to 100 °C; settled isothermal conditions; other regions "TBD" or "contact MLX" [S3] p47-48 | X | CT 24 and gap text line 39; SC accuracy cell line 22, [A5] line 139; CB lines 73, 83 | Score 10 falls to about 6.7 on pixel accuracy [A6]: raw -0.40, adjusted 3.73 to about 3.39. The "trails MLX90640 by 6 points" gap in CB line 58 shrinks to about 2.7 |
| melexis-mlx90640 | Object range | n/a | -40 to 300 °C [S3] p1 | N | CT 24 | none |
| melexis-mlx90640 | Ambient operating | not in row | -40 to 85 °C [S3] p1 | N | CT 24 | none |
| melexis-mlx90640 | Refresh rate | 0.5 to 64 Hz | 0.5 to 64 Hz, programmable [S3] p1, p17 | C | none | none |
| melexis-mlx90640 | FOV | 55 x 35 or 110 x 75° | BAB 55 x 35; BAA 110 x 75 [S3] p52 | C | none | none |
| melexis-mlx90640 | Supply | 3.3 V, below 23 mA | 3.0 / 3.3 / 3.6 V; IDD min 15, typ 20, max 25 mA (Table 5) while the feature list says below 23 mA [S3] p1, p9 | X (internal conflict, table wins) | CT 24; BM-08 line 39 (<76 mW), [A2] | Typ 20 mA x 3.3 V = 66 mW, max 25 mA = 82.5 mW; score 1.7 stays about 1.6 to 2.0 |
| melexis-mlx90640 | I2C | "I2C" | Default 0x33, programmable, up to 127 addresses, FM+ to 1 MHz, 5 V tolerant [S3] p9, p11 | N | CT 24 | none |
| melexis-mlx90640 | Pixel output | n/a | Raw IR words in RAM, temperature computed by host; no LSB in °C [S3] p15, p18 | N | CT 24 | none |
| melexis-mlx90640 | Datasheet revision | undated, "supply current seen via search summary" | Revision 11, 3 August 2018, SparkFun-hosted copy [S3] p2 | X | CT line 60 [S9]; BM line 70 | none (age flag, see Confidence) |
| melexis-mlx90641 | Resolution, package | 16x12; 4-lead TO-39 | 192 FIR pixels; 4-lead TO39 [S4] p1 | C | none | none (not scored) |
| melexis-mlx90641 | NETD | 0.1 K at 4 Hz (as listed) | Headline 0.1 K at 4 Hz; Table 12 at 1 Hz: BCA average 0.07 / min 0.04, BCB average 0.15 / min 0.07 K; To = Ta = 25 °C [S4] p1, p44-45 | C for headline; X (headline is not tabulated) | CT 25 | none (not scored) |
| melexis-mlx90641 | Accuracy | 1 °C (third party) | Frame ±1 °C and pixel zone 1 ±0.5 for To 0 to about 80 °C, Ta 0 to 50 °C (BCA, ±1.5 °C worked example); wider bands carry % terms; Ta 50 to 125 °C frame ±2.5 °C plus 3% [S4] p41-42 | X (frame, not pixel; conditions) | CT 25 | none |
| melexis-mlx90641 | Object range | -40 to +300 °C | -40 to 300 °C [S4] p1 | C | none | none |
| melexis-mlx90641 | Ambient range | -40 to +125 °C | E parts -40 to 85 °C; K parts -40 to 125 °C [S4] p6 | X (K variant only) | CT 25 | none |
| melexis-mlx90641 | Refresh rate | 0.5 to 64 Hz | 0.5 to 64 Hz [S4] p1, p16 | C | none | none |
| melexis-mlx90641 | FOV | 55 x 35 (third party); 110 x 75 unconfirmed | BCB 55 x 35; BCA 110 x 75 [S4] p46 | C (110 x 75 now confirmed) | CT 25 and gap text line 39 | none |
| melexis-mlx90641 | Supply | 3.3 V | 3.0 / 3.3 / 3.6 V; IDD min 10, typ 12, max 14 mA; no sleep mode [S4] p9, p43 | N (current) | CT 25 | none (typ 39.6 mW) |
| melexis-mlx90641 | I2C address | n/a | Default 0x33, programmable [S4] p9, p11 | N | CT 25 | none |
| melexis-mlx90642 | NETD | 65 mK at 2 Hz (vendor claim) | Feature list 0.065 K at 2 Hz; Table 21 at 2 Hz, TO = 30 °C, TA = 25 °C: BCA average 0.08, min 0.06 K; BCB average 0.11, min 0.10 K [S5] p1, p20 | X (headline is not the average) | CT 26; BM-10 line 41, [A3] line 83; SC noise cell line 23 and basis line 37, [A8] line 142; CB lines 45, 74; TS line 176 | Restated 0.08 x sqrt(10 / 2) = 0.179 K, not 0.145 K [A6]. Best score is no longer 0.145; MLX90642 noise 10 falls to about 8.1 (0.145 / 0.179) if 0.145 stays the scale, OURS 0.25 K gap narrows |
| melexis-mlx90642 | Accuracy | not read (neutral 5) | Frame ±1 °C; zone 1 ±0.5 (BCA) giving ±1.5 °C at To 0 to 75 °C, Ta 0 to 50 °C; BCB zones 1 and 2 only; most regions "TBD"; settled isothermal [S5] p18-19 | N | CT 26; SC accuracy cell line 22 and basis line 36; TS line 175 | Score 5 (neutral) becomes about 6.7 [A6]: raw +0.20 |
| melexis-mlx90642 | Resolution; package | 32x24; TO-39; pin compatible with MLX90640 | 768 pixels; 4-lead TO39; pin compatible [S5] p1, p4 | C | none | none |
| melexis-mlx90642 | Refresh rate | 2 to 16 Hz | 2, 4, 8 (default), 16 Hz [S5] p1, p16 | C | none | none |
| melexis-mlx90642 | FOV | 45 x 35 or 110 x 75° | BCB 45 x 35; BCA 110 x 75 [S5] p23 | C | none | none |
| melexis-mlx90642 | Output | on-chip linearised object temperature | Linearised To in RAM, 16-bit, LSB 0.02 °C (RAM/50); Ta RAM/100 [S5] p1, p15 | C (format N) | none | none |
| melexis-mlx90642 | Supply and power | 3.3 V; power n/a (neutral 5) | 3.0 / 3.3 / 3.6 V; IDD min 20, typ 28, max 35 mA at 25 °C [S5] p6 | N | CT 26 (Power cell); BM (add a row); SC power cell line 25 and basis line 39 | Power 5 (neutral) becomes about 1.4 (28 mA x 3.3 V = 92.4 mW) [A6]: raw -0.43, adjusted 4.13 to about 3.77 (this offsets the accuracy gain) |
| melexis-mlx90642 | Sleep | none | ISLEEP typ 2 µA, max 5 µA [S5] p6, p11 | N | BM line 58; SC [A6] line 140; CB line 62 | Not scored. 6.6 µW typ at 3.3 V is below the OURS 20 µW target |
| melexis-mlx90642 | I2C address | n/a | Default 0x66; programmable; 0x33 if the EEPROM address is 0 [S5] p16-17 | N | CT 26 | none |
| melexis-mlx90642 | Temperature range | n/a | Object -40 to 260 °C; ambient -40 to 85 °C (K variant to 125 °C "not released") [S5] p1-2 | N | CT 26 | none |
| omron-d6t-44l-06 | Elements | 4x4 (16 ch) | 4 x 4, P0 to P15 [S6] p2 | C | none | none |
| omron-d6t-44l-06 | Accuracy | ±3.0 °C max at Tx 45, Ta 45 (Vcc 5 V); second point illegible | ±1.5 °C max for (1) Tx 25 / Ta 25, (2) Tx 45 / Ta 25, (3) Tx 45 / Ta 45; ±3.0 °C max for (4) Tx 25 / Ta 45; all Vcc 5.0 V [S6] p2 | X | CT 27 and line 41; BM-11 line 42; SC accuracy cell line 22 and basis line 36 | Score 3.3 (10 x 1 / 3) becomes 6.7 (10 x 1 / 1.5) [A6]: raw +0.40, adjusted 2.44 to about 2.72; still 8th |
| omron-d6t-44l-06 | NETD | n/a | 0.14 °C, sampling rate not stated [S6] p2 | N | CT 27; SC noise cell line 23 | Neutral 5 becomes about 10 x 0.145 / 0.14 = 10 if used unrestated; not restatable (no rate) so stays neutral |
| omron-d6t-44l-06 | Ranges | not in row | Object 5 to 50 °C; ambient reference 5 to 45 °C; operating 0 to 50 °C [S6] p2 | N | CT 27 | none |
| omron-d6t-44l-06 | Supply | 5 V ±10%; 5 mA typ | 4.5 to 5.5 VDC; 5 mA typical [S6] p2 | C | none | none |
| omron-d6t-44l-06 | Interface and output | I2C (5 V levels) | "I2C compliant"; output code = 10 x temperature (°C), 0.1 °C units; address, frame rate and package size not stated [S6] p2 | C (format N) | CT 27 | none |
| omron-d6t-44l-06 | FOV | not in row | X 44.2°, Y 45.7° (50% of maximum output) [S6] p2 | N | CT 27 | none |
| omron-d6t-44l-06 | Datasheet date | "2013 application note A284-E1" | 2-page brochure "D6T Series MEMS Thermal IR Sensor", 5/2013, no revision [S6] p2 | X | CT line 65 [S14] | none |
| omron-d6t-32l-01a | all fields | distributor listing | not covered by the brochure [S6] | not checked | none | none |
| milesight-vs351 | Count accuracy | 80 to 90%, bidirectional, 2.7 m mount, 1.7 m target, 25 °C | "Detection rate": single person up to 99%, multiple people up to 95% (footnote: keep 40 to 50 cm between people); ceiling mount up to 3.0 m; passage width 4.9 m at 3 m; best at 15 to 30 °C [S7] p1-2 | X (frozen figure not in this datasheet; "up to" is not a conditioned figure) | CT 30; BM-13 line 44 and line 56; SC basis line 35; CB lines 14, 48, 72; TS none | BM-13 value 90 becomes 95 to 99 (different quantity: "detection rate"). Score 6 for on-sensor answers unchanged by rubric; gap OURS 8 vs 6 stays 2 |
| milesight-vs351 | Technology | thermopile node; battery version adds radar | PIR and thermopile; PIR does presence and schedules the thermopile; no radar mentioned [S7] p1 | X | CT 30 | On-sensor presence exists on this node (PIR), reinforcing score 6 |
| milesight-vs351 | Resolution | n/a | not stated [S7] | C | none | none |
| milesight-vs351 | Storage | up to 1000 timestamped records | "Data Storage, Data Retransmission"; no count [S7] p2 | X (not confirmed) | CT 30 | none |
| milesight-vs351 | Interface | LoRaWAN | LoRaWAN Class A (OTAA/ABP) and Milesight D2D; NFC configuration; USB 5 V / 1 A or 4 x 9000 mAh ER26500 cells [S7] p2 | C (rest N) | CT 30 | none |
| milesight-vs351 | Power and battery | n/a | Battery life about 1.5 years at 30-min interval, 25 °C, 1000 people per day, "laboratory conditions, guideline" [S7] p2 | N | CT 30 | none (no average power derivable: cell wiring not stated) |
| milesight-vs351 | Temperature accuracy | not published (neutral) | "Temperature" range -30 to 70 °C, accuracy ±0.5 °C, object or ambient not stated [S7] p2 | N | CT 30; SC accuracy cell line 22 | neutral stays (ambient, not shown to be object temperature) |
| milesight-vs351 | Frame readout | not stated | No frame interface listed; only counts over LoRaWAN [S7] p1-2 | N | CT line 45; CB line 15; SC privacy cell line 26; MRD line 56 | VS351 privacy score 5 (no published value) is understated: result-only by interface. OURS lead of 3 points on privacy may be 0 to 3 |
| milesight-vs351 | Package, environment | not in row | 100 x 70 x 21 mm; IP30; -20 to 60 °C operating [S7] p2 | N | CT 30 | none |

## Confidence

Confidence each COMP- row would get under the datasheet-mining rules now, with its reason (frozen rating in brackets) [A1] [A2]:

| COMP- row | Confidence now | Reason |
| --- | --- | --- |
| panasonic-grid-eye-amg8833 | Medium (Medium) | Vendor-hosted datasheet, but "Typ." accuracy and current have no stated conditions; price and breakout figures stay third party |
| heimann-sensor-htpa8x8d | Medium at most (Medium) | Third-party mirror, Rev.03 of 2016, NETD labelled "estimated"; Low if the 18-month rule is applied strictly until a current Heimann copy is found |
| heimann-sensor-htpa16x16d, heimann-sensor-htpa32x32d | Low (Low) | Not re-read |
| melexis-mlx90640 | Medium (Medium) | Datasheet states conditions (High content), but it is a SparkFun-hosted copy of Rev 11 (August 2018) with internal conflicts (23 mA against 15/20/25 mA; 0.1 K headline against 0.14 K table); High once the current Melexis-hosted revision matches |
| melexis-mlx90641 | High (Low) | Melexis-hosted, Rev 005 of 8-Jul-26, conditions stated (To = Ta = 25 °C, isothermal); headline NETD vs table noted |
| melexis-mlx90642 | High (Medium) | Melexis-hosted, Rev 003 of 19-Mar-25, conditions stated; headline NETD conflict is inside the document and the table governs |
| omron-d6t-44l-06 | Medium (Low) | Vendor brochure (May 2013) states accuracy conditions; NETD without a rate; older than 18 months, not a full datasheet; Farnell-hosted |
| omron-d6t-32l-01a, eps-global-paf9701c1, terabee-teraranger-evo-thermal-33 | Low (Low) | Not covered by any cached datasheet |
| milesight-vs351 | Medium (Low) | Datasheet from a distributor (m2mgermany), undated; "up to" detection rates with one condition footnote, so not High |

## Open questions

1. Pixel format "12-bit" and register 0x80 for Grid-EYE, plus the function of the INT pin: need the Panasonic reference specification the datasheet tells readers to request, or the Adafruit driver header cited in ADR-0002 (not a vendor source). ADR-0002 [A2] is confirmed for 0x68 and 0.25 °C only.
2. Is the VS351 count accuracy "80 to 90%" on the Milesight product page (not re-read), or from another VS351 document? Which figure should BM-13 use?
3. Is the MLX90640 copy on SparkFun (Rev 11, 2018) the current revision? Fetch from Melexis when reachable.
4. Heimann FOV: 20° (2016 overview) against 47 / 23° (2021 table). Find the current HTPA8x8d datasheet on heimannsensor.com.
5. Grid-EYE NETD uses the 4 centre pixels; MLX90640 and MLX90642 give all-pixel averages. A like-for-like noise basis for SC needs a decision (centre-pixel or all-pixel).
6. Should OURS sleep power (20 µW, state kept) be compared with MLX90642 (6.6 µW typ, frame lost)? Wake behaviour and data retention of competitors are not stated.

## Assumptions

- [A1] Confidence levels follow the datasheet-mining rules: High needs a vendor datasheet that states the conditions; Medium is a datasheet that omits conditions for a key number, or a claim; Low is third-party, estimated, announced-only or in conflict. The 18-month staleness policy is treated as "flag, re-check, and cap at Medium" for products still on sale, not as an automatic Low, where the cached document is the vendor's own. This is a judgement.
- [A2] The Heimann mirror is capped at Medium as instructed; the SparkFun, Farnell and m2mgermany copies are distributor or third-party hosts of vendor documents. No file hash was compared against a vendor-hosted copy.
- [A3] I read the Panasonic, Heimann, MLX90640 and Milesight PDFs directly. The MLX90641, MLX90642 and Omron D6T values were extracted by three separate read-only sub-readers working on the cached PDFs, each quoting page numbers; I did not re-read those pages myself. Page numbers for the MLX90641 ("of 57") and MLX90642 ("of 40") are printed page numbers; for D6T and Milesight they are PDF page indexes. Spot-check before any ECO relies on a single figure.
- [A4] The Panasonic cover pages in the extracted text did not resolve whether 4.3 mm or 5.3 mm is the overall height; I report both.
- [A5] Frozen score formulas are those of SC: noise 10 x 0.145 K / value, accuracy 10 x 1 °C / value, power 10 x 13.2 mW / value, weights 0.12 each, evidence multiplier 0.85 (Medium) and 0.70 (Low).
- [A6] Illustrative recomputation, not a replacement scorecard. Noise at 10 frames/s for MLX90640 BAA: 0.14 K x sqrt(10 / 1) = 0.443 K, score 10 x 0.145 / 0.443 = 3.3. MLX90642: 0.08 K x sqrt(10 / 2) = 0.179 K. Grid-EYE 0.16 K at 10 fps given directly, score 10 x 0.145 / 0.16 = 9.1. Accuracy: 10 x 1 / 1.5 = 6.7. Power: 28 mA x 3.3 V = 92.4 mW, 10 x 13.2 / 92.4 = 1.4. Raw total change = weight x score change; adjusted = raw x multiplier. Effect sizes: Grid-EYE noise +4.1 x 0.12 = +0.49; MLX90640 accuracy -3.3 x 0.12 = -0.40; MLX90642 accuracy +1.7 x 0.12 = +0.20 and power -3.6 x 0.12 = -0.43; D6T accuracy +3.4 x 0.12 = +0.40. OURS (raw 6.95, adjusted 4.86, SC Weighted totals line 106) stays first in every combination tried (best competitor adjusted about 4.4).
- [A7] Power in mW for supply currents uses 3.3 V (the nominal supply of each part); the D6T runs at 5 V.

## Sources

- [S1] Panasonic Industry, "Infrared Array Sensor Grid-EYE, Surface Mount Type, AMG88xx (High performance type)", characteristics pages dated 10-Feb-23, legal pages 10-May-24 and 30-Jun-23, https://industrial.panasonic.com/cdbs/www-data/pdf/ADI8000/ADI8000C66.pdf (accessed 2026-12-15; vendor-hosted; sha256 6f6f38c0...4f8f)
- [S2] Heimann Sensor GmbH, "HTPA8x8d Infrared Thermopile Array Sensor" overview, Rev.03 / 15.02.2016, https://azimp.ru/upload/pdf-static/Heimann%20Sensor/matrix/Overview-HTPA8x8d_Rev3.pdf (accessed 2026-12-15; third-party mirror, the heimannsensor.com URL returned 404; sha256 7d3567b9...6e294)
- [S3] Melexis, "MLX90640 32x24 IR array Datasheet", Revision 11, 3 August 2018, https://cdn.sparkfun.com/assets/3/1/c/6/f/MLX90640-Datasheet.pdf (accessed 2026-12-15; hosted by SparkFun; sha256 378f5a67...6a35af)
- [S4] Melexis, "MLX90641 16x12 IR array Datasheet", Datasheet Rev 005, 8-Jul-26, DOC#3901090641, https://www.melexis.com/-/media/files/documents/datasheets/mlx90641-datasheet-melexis.pdf (accessed 2026-12-15; vendor-hosted; sha256 4f6594ca...a1974)
- [S5] Melexis, "MLX90642 32x24 InfraRed (IR) array Datasheet", Datasheet Rev 003, 19-Mar-25, DOC#3901090642, https://www.melexis.com/-/media/files/documents/datasheets/mlx90642-datasheet-melexis.pdf (accessed 2026-12-15; vendor-hosted; sha256 d95db1fc...61038)
- [S6] Omron Electronic Components, "D6T Series MEMS Thermal IR Sensor" (2-page brochure), printed 5/2013, https://www.farnell.com/datasheets/1788363.pdf (accessed 2026-12-15; Farnell-hosted, Omron's own site answered 403; sha256 c1f83d7a...6f39ee)
- [S7] Milesight, "VS350 Datasheet" covering the VS351 Mini AI Thermopile People Counter, no date or revision printed (file name says V1.0), https://www.m2mgermany.de/shop/media/webshop_dl/Milesight/7480_VS351%20Datasheet%20V1.0.pdf (accessed 2026-12-15; hosted by m2mgermany; sha256 7e7f59cf...8d197)
- [S8] Project files (frozen): `docs/product-research/competition/{competitors,benchmarks,scorecard,competitive-brief}.md`, `docs/product-research/requirements/target-spec-sheet.md`, `docs/product-research/requirements/interfaces.md`, `docs/decisions/ADR-0002-host-interface-and-pilot-pins.md`, `sources-cache/manifest.json`, read 2026-12-15.
