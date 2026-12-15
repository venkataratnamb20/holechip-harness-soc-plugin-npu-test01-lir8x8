# Competitors: LIR 8x8 thermopile infrared array temperature-sensor SoC

| Document | Version | Status | Date | Owner |
| --- | --- | --- | --- | --- |
| LIR-PR-COMPETITORS | 1.0 | Approved | 2026-12-15 | competitive-analyst |

Project: lir · Segment: edge (low-resolution thermopile infrared array sensors and readout ICs, commercial) · As of: 2026-12-15

## Method

- One row per sensor SKU or family variant that sells into low-resolution (up to about 32x32) non-contact thermal sensing. LIR is a non-NPU SoC, so the contract Competitor table is kept and the NPU columns are re-purposed as stated in [A1].
- Unknown values are `n/a`, never blank and never guessed. Numbers are copied as the source states them.
- Confidence: `High` = vendor datasheet read in full with conditions; `Medium` = vendor page, press release or datasheet excerpt with partly stated conditions; `Low` = third-party listing, distributor, estimate, discontinued or unresolved conflict. No row is High: the vendor PDFs could not be read as text in this run and several vendor sites returned HTTP 403 (see [A3]).
- Marketing or "estimated" figures (for example "NETD (estimated)") are flagged in the row and in Gaps and conflicts.

## Competitor table

| ID | Vendor | Product | Segment | Process | Peak TOPS | Precision | Power (W) | TOPS/W | Memory | Interfaces | Software | Source | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| COMP-panasonic-grid-eye-amg8833 | Panasonic | Grid-EYE AMG8833 | Thermopile array sensor, 8x8 (64 px), SMD | n/a | n/a | 8x8; accuracy ±2.5 °C; object range 0 to 80 °C (high gain); NETD n/a | 0.015 typ [A2] | n/a | n/a | I2C; 1 or 10 frames/s; FOV 60° (standard); 3.3 V; 11.6 x 8 x 4.3 mm | Panasonic datasheet and app notes; SparkFun Qwiic breakout $49.95 retail; DigiKey about $18.43 each at 1000 tape-and-reel [S20] | [S1], [S2], [S3], [S20] | Medium |
| COMP-heimann-sensor-htpa8x8d | Heimann Sensor | HTPA8x8d | Thermopile array sensor, 8x8, TO-46 | n/a | n/a | 8x8; NETD 100 mK at 1 Hz (vendor estimate); 16-bit ADC; accuracy n/a | 0.013 typ [A2] | n/a | Internal EEPROM holds calibration data | I2C; up to 89 Hz (highest resolution) to 800 Hz (lowest); FOV 47 x 47° or 23 x 23° variants; 3.3 V ± 0.3 V, 4 mA ± 0.5 mA; TO-46 | Heimann application shield and developer sets via Boston Electronics; price n/a | [S4], [S5] | Medium |
| COMP-heimann-sensor-htpa16x16d | Heimann Sensor | HTPA16x16d | Thermopile array sensor, 16x16 | n/a | n/a | 16x16; NETD about 155 to 160 mK typ (distributor table); accuracy n/a | n/a | n/a | n/a | I2C; FOV 90 x 90°, 45 x 45° or 16 x 16° by lens; frame rate n/a; supply n/a | n/a | [S5] | Low |
| COMP-heimann-sensor-htpa32x32d | Heimann Sensor | HTPA32x32d | Thermopile array sensor, 32x32 | n/a | n/a | 32x32; NETD 150 mK at 1 Hz (vendor estimate), 370 mK typ for the 95 x 95° optic; accuracy n/a | n/a | n/a | n/a | I2C; 2 to 60 Hz full frame, 8 to 240 Hz quarter frame; FOV 95 x 95° (one optic); supply n/a | Used in lawn-mower robots [S7]; price n/a | [S5], [S6], [S7] | Low |
| COMP-melexis-mlx90640 | Melexis | MLX90640 | Thermopile array sensor, 32x24 (768 px), TO-39 | n/a | n/a | 32x24; NETD 0.1 K RMS at 1 Hz; accuracy typ ±1 °C; object range n/a | 0.076 max [A2] | n/a | n/a | I2C; 0.5 to 64 Hz programmable; FOV 55 x 35° or 110 x 75°; 3.3 V, below 23 mA | Melexis MLX90640 API and driver library; DigiKey $35.32 for one, $28.40 each at 100 [S21] | [S8], [S9], [S10], [S21] | Medium |
| COMP-melexis-mlx90641 | Melexis | MLX90641 | Thermopile array sensor, 16x12 (192 px), TO-39 | n/a | n/a | 16x12; NETD 0.1 K at 4 Hz (as listed); accuracy 1 °C (third-party listing); object range -40 to +300 °C | n/a | n/a | n/a | I2C; programmable refresh 0.5 to 64 Hz; FOV 55 x 35° (third-party listing); 3.3 V; ambient operating -40 to +125 °C; 4-lead TO-39 | Melexis library; price n/a | [S11], [S12] | Low |
| COMP-melexis-mlx90642 | Melexis | MLX90642 | Thermopile array sensor, 32x24 (768 px), TO-39, launched April 2025 | n/a | n/a | 32x24; NETD 65 mK at 2 Hz (vendor claim); on-chip linearised object temperature output | n/a | n/a | n/a | I2C; 2 to 16 Hz; FOV 45 x 35° or 110 x 75°; 3.3 V; pin compatible with MLX90640 | Melexis library; price n/a | [S13] | Medium |
| COMP-omron-d6t-44l-06 | Omron | D6T-44L-06 | Thermopile MEMS sensor, 4x4 (16 ch) | n/a | n/a | 4x4; accuracy ±3.0 °C max at Tx 45 °C, Ta 45 °C (Vcc 5.0 V); NETD n/a | 0.025 typ [A2] | n/a | n/a | I2C (5 V levels); 5 V ± 10%; 5 mA typ | Omron D6T application note; price n/a | [S14] | Low |
| COMP-eps-global-paf9701c1 | EPS Global | PAF9701C1 | Thermopile array sensor, 8x8, recent entrant | n/a | n/a | 8x8; accuracy ±1 °C; range -20 to 380 °C (breakout listing); NETD n/a | n/a | n/a | n/a | I2C and UART; report rate 360 Hz; FOV 60°; package 9.7 x 4.7 x 2.75 mm | Pesky Products breakout $49.95 (no longer sold); chip price on request | [S15], [S16], [S17] | Low |
| COMP-terabee-teraranger-evo-thermal-33 | Terabee | TeraRanger Evo Thermal 33 | Thermal camera module, 32x32 (discontinued) | n/a | n/a | 32x32; accuracy ±3 °C; range -20 to 1000 °C (reseller listing) | n/a | n/a | n/a | USB 2.0 micro-B and UART; 14 Hz; FOV 33°; 12 g | Terabee SDK; price n/a | [S18], [S19] | Low |
| COMP-milesight-vs351 | Milesight | VS351 | Thermopile people-counter node, on-device count, LoRaWAN | n/a | n/a | thermopile array (resolution n/a); bidirectional count accuracy 80 to 90% at 2.7 m mounting height, 1.7 m target height, 25 °C (vendor claim) | n/a | n/a | Stores up to 1000 timestamped records | LoRaWAN; battery version adds radar for presence | Milesight cloud and LoRaWAN tools; price n/a | [S22], [S23] | Low |
| COMP-omron-d6t-32l-01a | Omron | D6T-32L-01A | Thermopile MEMS sensor module, 32x32 (1024 el) | n/a | n/a | 32x32; accuracy ±3 °C (distributor listing); range 0 to 200 °C; NETD n/a | n/a | n/a | n/a | I2C; FOV 58° x 58°; supply 5.5 V max; module, 4 pins; output is per-pixel temperature, no on-chip presence output found | D6T-32L distributor price about £107 (UK, single) [S24]; Omron datasheet behind login | [S24] | Low |

## Gaps and conflicts

- Primary datasheets were not read as text: Melexis (MLX90640, MLX90641, MLX90642) and Heimann vendor pages returned HTTP 403, and the Panasonic, Melexis and Heimann PDFs came back as compressed binary with no PDF text tool available in this environment. Rows therefore rest on vendor product pages, press releases and search-result excerpts of datasheets; none is High. Re-read the datasheets before G2 (RISK-017).
- NETD is `n/a` for Panasonic AMG88xx, Omron D6T, PAF9701C1 and Terabee; no source in this run states it. Heimann NETD figures are labelled "estimated" by the vendor [S4], so they are marketing-grade.
- COMP-heimann-sensor-htpa32x32d: NETD 150 mK at 1 Hz (estimate) versus 370 mK typ for the 95 x 95° optic [S5], [S6]; different optics, unresolved, so Low.
- COMP-heimann-sensor-htpa8x8d: the assortment table lists two FOV variants (47 x 47° and 23 x 23°), dated Rev.9, 2021 [S5]; confirm current ordering codes.
- COMP-melexis-mlx90640: the search found "typical object accuracy 1 °C" and a flyer value of ±1 °C [S8]; a ±1.5 °C figure was not found. MLX90641 FOV (55 x 35°) comes only from a third-party listing; a 110 x 75° option is unconfirmed [S11].
- COMP-panasonic-grid-eye-amg8833: accuracy ±2.5 °C is from a distributor listing for the high-gain part [S3]; the Panasonic page states no accuracy or supply current [S1]. The 4.5 mA is a SparkFun breakout figure [S2]. The AMG8834, AMG8853 and AMG8854 variants (other gain, 5 V, narrow or wide FOV) are not given their own rows because their ordering table was unreadable [S1]. Panasonic datasheet dated 28.05.2024 exists but was not read.
- COMP-omron-d6t-44l-06: the second accuracy point is illegible in the copy found [S14]. The 1x8 D6T-8L variant is unresolved (suffix -06 versus -09), so no row. Omron D6T data is a 2013 application note, older than 18 months, so Low.
- COMP-eps-global-paf9701c1: the chip's manufacturer is not stated in any source seen; EPS Global is the distributor listing [S16], so Vendor shows the listing party. The claim of under half the AMG8833 run-mode power and over twice the accuracy is the breakout seller's [S15]. Chip power is `n/a`.
- COMP-terabee-teraranger-evo-thermal-33: discontinued [S18]; kept as a landscape reference. Weight is given as 12 g and as 9 g plus 3 g [S18], [S19].
- Not found in this run, so not rowed: Excelitas and TE Connectivity thermopile arrays, Seeed Grove MLX90640 camera pricing (a Seeed module would share the Melexis chip row), and any open-source or ASIC-only thermopile readout product. A search for a dedicated 8x8 readout-ASIC paper returned none; only the Heimann 80x64 conference paper appeared. Higher-resolution Heimann parts (80x64, 160x120) are out of scope for an 8x8 target.
- On-sensor presence or count (PM question): no thermopile die or array vendor in this set states a presence, count or alarm output. Panasonic, Melexis, Heimann and Omron D6T parts output temperatures and leave analytics to the host [S1], [S8], [S24]; Heimann says the number of people can be derived from its 32x32 sensor, not that the sensor reports it (Heimann person-detection page, seen via search summary only). The only on-device counter found is the Milesight VS351 node, a finished LoRaWAN product, not a component [S22], [S23]. No competitor was found with a result-only (no frame readout) mode: the VS351 reports counts, but whether it can emit frames was not stated. Omron "on-module processing" was not confirmed: the D6T-32L listing shows per-pixel temperature output, and the D6T-1A-01 distributor text mentions stationary human presence detection without saying whether it is an on-chip output [S24].
- Volume prices found: Grid-EYE AMG8833 about $18.43 each at 1000 [S20] and MLX90640 $28.40 each at 100 [S21] are above the MRD's USD 2 to 15 package range and USD 12 module ASP (MRD [S3], [A2]); both are distributor listings, so they are indicative.
- Omron D6T-8L (1x8) is not rowed (suffix unresolved); other Grid-EYE variants are not rowed because their ordering table is unreadable. Out-of-class arrays (Heimann 80x64 and larger, Excelitas, TE) are noted only: none was found or in scope.
- No Process node is stated by any vendor; no public price is stated for any bare sensor other than the breakouts noted above.

## Sources

- [S1] Panasonic Industry Europe, "IR Thermopile Array Sensor - Grid-EYE" product page, undated, https://industry.panasonic.eu/products/components/sensors/ir-thermophile-array-sensor-grid-eye (accessed 2026-12-14)
- [S2] SparkFun, "Grid-EYE Infrared Array Breakout - AMG8833 (Qwiic)" SEN-14607, undated, https://www.sparkfun.com/products/14607 (accessed 2026-12-14)
- [S3] Mouser, "Panasonic Grid-EYE Infrared Array Sensors" listing (accuracy ±2.5 °C, 0 to 80 °C), undated, https://www.mouser.in/en/new/panasonic/panasonic-grid-eye-infrared-array-sensors/ (accessed 2026-12-14; seen via search summary)
- [S4] Heimann Sensor, "Overview HTPA8x8d Rev3", undated, mirror at https://azimp.ru/upload/pdf-static/Heimann Sensor/matrix/Overview-HTPA8x8d_Rev3.pdf (accessed 2026-12-14; values seen via search summary)
- [S5] Boston Electronics, "HTPA assortment" (Heimann table, Rev.9, 2021), https://boselec.com/products/htpa-assortment (accessed 2026-12-14; seen via search summary)
- [S6] Heimann Sensor, "Overview HTPA32x32d Rev3", undated, mirror at https://azimp.ru/upload/pdf-static/Heimann Sensor/matrix/Overview-HTPA32x32d_Rev3.pdf (accessed 2026-12-14; seen via search summary)
- [S7] Heimann Sensor, home page, undated, https://www.heimannsensor.com/ (accessed 2026-12-14)
- [S8] Melexis, "Far infrared thermal sensor array (32x24 RES)" MLX90640 product page and flyer, undated, https://melexis.com/mlx90640 (accessed 2026-12-14; direct fetch returned HTTP 403, seen via search summary)
- [S9] Melexis, MLX90640 datasheet copy, undated, https://cdn.sparkfun.com/assets/3/1/c/6/f/MLX90640-Datasheet.pdf (accessed 2026-12-14; supply current seen via search summary)
- [S10] Mouser, "Melexis MLX90640 Far Infrared Thermal Sensor", undated, https://www.mouser.in/new/melexis/melexis-mlx90640-fir-sensor (accessed 2026-12-14)
- [S11] Melexis, "Far infrared thermal sensor array (16x12 RES)" MLX90641 product page and third-party parts listing, undated, https://melexis.com/mlx90641 (accessed 2026-12-14; seen via search summary)
- [S12] Melexis, "Datasheet for MLX90641", Revision 4, September 2023, https://www.melexis.com/de/documents/documentation/datasheets/datasheet-mlx90641 (accessed 2026-12-14; revision listing only, not read)
- [S13] Melexis, "Melexis Redefines Thermographic Sensing with the MLX90642 32x24 IR Array", 10 April 2025, https://www.melexis.com/en/news/2025/10apr2025-melexis-redefines-thermographic-sensing-with-the-mlx90642-32x24-ir-array (accessed 2026-12-14; seen via search summary)
- [S14] Omron, "D6T MEMS thermal sensor application note A284-E1", 2013, https://components.omron.com/eu-en/ds_related_pdf/A284-E1.pdf (accessed 2026-12-14; direct fetch returned HTTP 403, seen via search summary and a Farnell datasheet copy)
- [S15] Hackster.io, "Pesky Products' PAF9701C1 Breakout Is a Cheap, Energy-Efficient Introduction to Thermal Imaging", undated, https://www.hackster.io/news/pesky-products-paf9701c1-breakout-is-a-cheap-energy-efficient-introduction-to-thermal-imaging-b3db19dbec18 (accessed 2026-12-14)
- [S16] EPS Global, "PAF9701C1" product listing, undated, https://www.epsglobal.com/products/semiconductors/sensing-and-haptics/health-management/paf9701c1 (accessed 2026-12-14)
- [S17] Tindie (Pesky Products), "PAF9701 thermal imaging sensor", undated, https://www.tindie.com/products/onehorse/paf9701-thermal-imaging-sensor (accessed 2026-12-14)
- [S18] Terabee, "TeraRanger Evo Thermal 33", undated, https://terabee.com/?p=386 (accessed 2026-12-14)
- [S19] exp-tech, "TeraRanger Evo Thermal 33" reseller listing, undated, https://exp-tech.de/en/products/teraranger-evo-thermal-33 (accessed 2026-12-14)
- [S20] DigiKey, "AMG8833 Panasonic Grid-EYE" listing (10-AMG8833TR-ND, 1000-unit tape-and-reel), undated, https://www.digikey.com/en/products/detail/panasonic-electronic-components/AMG8833/22230191 (accessed 2026-12-15; seen via search summary)
- [S21] DigiKey, "MLX90640ESF-BAB-000-SP Thermal Image Sensor 32H x 24V TO-39", undated, https://www.digikey.com/en/products/detail/melexis-technologies-nv/MLX90640ESF-BAB-000-SP/8638466 (accessed 2026-12-15; 100-unit price from the Mexico listing, seen via search summary)
- [S22] Milesight, "VS351 Mini AI Thermopile People Counter" product page, undated, https://www.milesight.com/iot/product/lorawan-sensor/vs351 (accessed 2026-12-15; seen via search summary)
- [S23] Milesight, "VS350/VS351 Datasheet V1.0", undated, https://www.m2mgermany.de/shop/media/webshop_dl/Milesight/7480_VS351%20Datasheet%20V1.0.pdf (accessed 2026-12-15; seen via search summary)
- [S24] Farnell UK, "D6T-32L-01A Omron MEMS thermal sensor" listing, undated, https://uk.farnell.com/omron/d6t-32l-01a/mems-thermal-sensor-0-to-200deg/dp/3406468 (accessed 2026-12-15; seen via search summary)

## Assumptions

- [A1] LIR is a thermopile sensor SoC, not an NPU. Peak TOPS and TOPS/W are `n/a`. Precision carries resolution, NETD, accuracy and temperature range; Segment carries the sensor class and package; Interfaces carries bus, frame rate, FOV, supply and package; Memory carries on-chip calibration storage; Software carries ecosystem and public price. Scorecard criteria for these fields are set later from the S1 workload catalogue.
- [A2] Power (W) is derived as supply voltage times supply current from the same row: Grid-EYE 3.3 V x 4.5 mA = 0.015 W (breakout figure [S2], typ); HTPA8x8d 3.3 V x 4 mA = 0.013 W (typ [S4]); MLX90640 3.3 V x 23 mA = 0.076 W (an upper bound from "below 23 mA" [S9]); D6T-44L 5 V x 5 mA = 0.025 W (typ [S14]). Conditions such as frame rate are not stated, so treat these as indicative.
- [A3] Several vendor datasheets could not be read as text (HTTP 403 or binary PDFs without a PDF text tool). Values taken from search-result summaries of those pages are reported as the summaries stated them and capped at Medium. Direct re-verification against the datasheets is required before G2 (RISK-017).
- [A5] Phase B added the Milesight VS351 (finished node, kept because it is the only on-device counter found) and the D6T-32L-01A; distributor prices are copied as listed and are not Panasonic or Melexis list prices.
- [A4] Products are included if announced and sold on or before 2026-12-14; the discontinued Terabee module is kept as a landscape reference only. Product data older than about 18 months is flagged and not rated above Low unless re-checked.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-14 | competitive-analyst | First draft: 10 thermopile array and sensor rows, sources and gaps |
| 0.2 | 2026-12-15 | competitive-analyst | Added VS351 and D6T-32L-01A rows, volume prices, on-sensor analytics finding |
| 0.3 | 2026-12-15 | competitive-analyst | As-of date 2026-12-15; datasheet re-verification moved to before G2 (RISK-017) |
| 1.0 | 2026-12-15 | gate-reviewer | Approved for G1 |
