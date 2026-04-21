# DCR x Jammertest overlap audit

For each of the seven DCR captures, this lists every Jammertest slot whose
planned UTC window intersects the capture window (>=1 s overlap), ordered
by slot start.  Geometry columns are the Rx->emitter slant range, range
rate, and predicted Doppler shift at the capture centre frequency,
evaluated at the capture midpoint.  `in` band overlap means the slot's
constellation bands fall inside the capture's baseband window; `out`
means they do not.

## Capture 6189228  (L1-narrow, 27s)

- UTC: 2025-09-15T14:10:24.500Z  to  2025-09-15T14:10:51.500Z
- fc = 1575 MHz, fs = 62.50 MS/s, BAQ
- Rx subpoint @ mid: (69.40 N, 5.27 E)
- Range to Bleik @ mid: 744.3 km, r_dot = +1941 m/s

| test_id | name | loc | P (W) | bands | in-band? | range (km) | dop @ fc (kHz) |
|---|---|---|---:|---|:-:|---:|---:|
| 1.4.6 | Jammer F8.1: 50 W PRN: L1, G1, L2, L5, E6, Chiprate: 10 MHz | Test Area 1 | 0 | L1,E1,B1C,G1,L2,L5,E5a,B2a,E6 | in | 744.3 | -10.2 |
| 1.1.20 | Jammer H6.1 | Test Area 2 | 0 | G1,L1,E1,B1C | in | 742.5 | -9.5 |

## Capture 6195833  (L1-narrow, 27s)

- UTC: 2025-09-16T12:42:24.598Z  to  2025-09-16T12:42:51.598Z
- fc = 1575 MHz, fs = 62.50 MS/s, BAQ
- Rx subpoint @ mid: (67.27 N, 25.02 E)
- Range to Bleik @ mid: 752.5 km, r_dot = +1002 m/s

| test_id | name | loc | P (W) | bands | in-band? | range (km) | dop @ fc (kHz) |
|---|---|---|---:|---|:-:|---:|---:|
| 1.11.11 | Motorcade while jammer vehicle is in the middle of the motor | Test Area 3 | 1 | G1,L1,E1,B1C,L2,L5,E5a,B2a | in | 750.7 | -5.6 |

## Capture 6196221  (L1-narrow, 27s)

- UTC: 2025-09-16T14:18:13.500Z  to  2025-09-16T14:18:40.500Z
- fc = 1575 MHz, fs = 62.50 MS/s, BAQ
- Rx subpoint @ mid: (69.74 N, 3.73 E)
- Range to Bleik @ mid: 782.7 km, r_dot = +1871 m/s

| test_id | name | loc | P (W) | bands | in-band? | range (km) | dop @ fc (kHz) |
|---|---|---|---:|---|:-:|---:|---:|
| 1.11.4 | Driving with dual-band jammer in vehicle overtaking the test | Test Area 3 | 6.31 | G1,L1,E1,B1C,B1I,G2,L2,E5b,B2b,B2I,G3,L5 | in | 785.7 | -10.2 |
| 1.20.7 | 3 jammers at 50 meters from center H1.1, H1.4 and H1.5 | Test Area 2 | 3 | L1,E1,B1C,L2 | in | 781.4 | -9.2 |

## Capture 6212012  (wideband, 3s)

- UTC: 2025-09-17T14:25:48.243Z  to  2025-09-17T14:25:51.243Z
- fc = 1390 MHz, fs = 666.67 MS/s, raw int16
- Rx subpoint @ mid: (71.54 N, 4.29 E)
- Range to Bleik @ mid: 798.6 km, r_dot = +141 m/s

| test_id | name | loc | P (W) | bands | in-band? | range (km) | dop @ fc (kHz) |
|---|---|---|---:|---|:-:|---:|---:|
| 2.10.3 | Circle of 3 stationary jammers, 2 moving jammers L1, L2 and  | Test Area 2 | 4 | JAM L1, L2,SPOOF L1 C/A, E1 | in | 801.1 | -0.1 |
| 1.11.4 | Driving with dual-band jammer in vehicle overtaking the test | Test Area 3 | 6.31 | G1,L1,E1,B1C,B1I,G2,L2,E5b,B2b,B2I,G3,L5 | in | 799.8 | -1.0 |

## Capture 6212364  (wideband, 3s)

- UTC: 2025-09-17T12:50:34.500Z  to  2025-09-17T12:50:37.500Z
- fc = 1390 MHz, fs = 666.67 MS/s, raw int16
- Rx subpoint @ mid: (67.08 N, 22.84 E)
- Range to Bleik @ mid: 716.5 km, r_dot = +1504 m/s

| test_id | name | loc | P (W) | bands | in-band? | range (km) | dop @ fc (kHz) |
|---|---|---|---:|---|:-:|---:|---:|
| 1.11.11 | Motorcade while jammer vehicle is in the middle of the motor | Test Area 3 | 6.31 | G1,L1,E1,B1C,L2,L5,E5a,B2a | in | 715.7 | -7.3 |
| 2.2.2 | Small position jump, with initial and continuous jamming | Test Area 1 | 0.316 | L1,L2,L5,E1,E5a,E5b,E6 | in | 716.5 | -7.0 |

## Capture 6225807  (L1-narrow, 3s)

- UTC: 2025-09-18T12:58:09.500Z  to  2025-09-18T12:58:12.500Z
- fc = 1575 MHz, fs = 62.50 MS/s, raw int16
- Rx subpoint @ mid: (68.19 N, 22.05 E)
- Range to Bleik @ mid: 664.4 km, r_dot = +345 m/s

| test_id | name | loc | P (W) | bands | in-band? | range (km) | dop @ fc (kHz) |
|---|---|---|---:|---|:-:|---:|---:|
| 0.3.1 | Ad hoc test | Test Area 2 | 0 | N/A | out | 664.3 | -1.0 |
| 2.6.3 | Spoofing: Motorcade is driving while the spoofed position is | Test Area 3 | 0.001 | B1,L1,E1,G1 | in | 663.0 | -2.2 |

## Capture 6235889  (wideband, 3s)

- UTC: 2025-09-19T13:06:05.500Z  to  2025-09-19T13:06:08.500Z
- fc = 1390 MHz, fs = 666.67 MS/s, raw int16
- Rx subpoint @ mid: (68.06 N, 19.93 E)
- Range to Bleik @ mid: 638.4 km, r_dot = +837 m/s

| test_id | name | loc | P (W) | bands | in-band? | range (km) | dop @ fc (kHz) |
|---|---|---|---:|---|:-:|---:|---:|
| 0.1.1 | Grace period | Test Area 2 | 0 | N/A | in | 637.0 | -3.1 |
| 0.1.1 | Grace period | Test Area 3 | 0 | N/A | in | 637.9 | -4.2 |
