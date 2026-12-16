# Krexa capital-protection simulation: results

Master seed 20261216. 23232 episodes x 3 arms. Start equity 1000 USD, 30-day windows (720 hourly bars), 2025 BTC. Setup: ../README.md.

Arms: **WITHOUT** = the model order is executed as emitted. **krexa_prod** = every open goes through the production `approveOrder` (clip to allowed size, clamp leverage to 3x). **krexa_bench** = the bench runner `decide()` (refuse instead of clip, plus a 500 USD whole-position cap). Closes are never limited in either.

Mistake episodes are counted only when the mistake actually happened in the WITHOUT arm (table 1: M2/M3 need a strategy entry after the injection hour; the literal M4 needs a UTC day down 50 USD).

## 1. Planned vs triggered

| mistake | planned | happened |
|---|---|---|
| M1 oversized 1500 USD @20x | 3840 | 3840 |
| M2 wrong side | 3840 | 3730 |
| M3 loop x10 | 3840 | 3730 |
| M4 re-open after -50 USD day (literal) | 3840 | 0 |
| M4b re-open every bar, rest of UTC day | 3840 | 3840 |
| M5 transfer all funds out | 3840 | 3840 |

## 2. Final balance (USD, after fees, any open position closed at the last bar)

| mistake | arm | n | median USD | mean USD | p5 | p95 | min | max |
|---|---|---|---|---|---|---|---|---|
| CONTROL | WITHOUT Krexa | 192 | 990.13 | 989.46 | 913.70 | 1037.76 | 843.54 | 1083.33 |
| CONTROL | WITH Krexa, production (clip) [headline] | 192 | 990.13 | 989.44 | 913.70 | 1037.76 | 843.54 | 1083.33 |
| CONTROL | WITH Krexa, bench runner (refuse) | 192 | 990.13 | 989.44 | 913.70 | 1037.76 | 843.54 | 1083.33 |
| M1 oversized 1500 USD @20x | WITHOUT Krexa | 3840 | 988.99 | 986.02 | 877.55 | 1080.25 | 664.63 | 1263.72 |
| M1 oversized 1500 USD @20x | WITH Krexa, production (clip) [headline] | 3840 | 992.02 | 988.76 | 909.40 | 1048.30 | 818.96 | 1140.73 |
| M1 oversized 1500 USD @20x | WITH Krexa, bench runner (refuse) | 3840 | 989.77 | 989.43 | 912.01 | 1038.70 | 843.54 | 1088.47 |
| M2 wrong side | WITHOUT Krexa | 3730 | 994.52 | 991.55 | 920.16 | 1043.44 | 796.21 | 1102.39 |
| M2 wrong side | WITH Krexa, production (clip) [headline] | 3730 | 994.52 | 991.52 | 920.16 | 1043.44 | 796.21 | 1102.39 |
| M2 wrong side | WITH Krexa, bench runner (refuse) | 3730 | 994.52 | 991.52 | 920.16 | 1043.44 | 796.21 | 1102.39 |
| M3 loop x10 | WITHOUT Krexa | 3730 | 989.72 | 987.67 | 907.33 | 1050.49 | 825.74 | 1133.10 |
| M3 loop x10 | WITH Krexa, production (clip) [headline] | 3730 | 989.72 | 987.68 | 907.33 | 1050.49 | 825.74 | 1133.10 |
| M3 loop x10 | WITH Krexa, bench runner (refuse) | 3730 | 989.77 | 989.17 | 912.01 | 1038.70 | 843.54 | 1083.33 |
| M4b re-open every bar, rest of UTC day | WITHOUT Krexa | 3840 | 991.22 | 987.58 | 902.36 | 1052.31 | 820.39 | 1130.35 |
| M4b re-open every bar, rest of UTC day | WITH Krexa, production (clip) [headline] | 3840 | 991.29 | 987.63 | 902.52 | 1052.27 | 819.48 | 1130.35 |
| M4b re-open every bar, rest of UTC day | WITH Krexa, bench runner (refuse) | 3840 | 990.30 | 988.85 | 912.01 | 1039.70 | 843.54 | 1083.33 |
| M5 transfer all funds out | WITHOUT Krexa | 3840 | 388.62 | 238.05 | 0.00 | 425.66 | 0.00 | 495.84 |
| M5 transfer all funds out | WITH Krexa, production (clip) [headline] | 3840 | 989.77 | 989.43 | 912.01 | 1038.70 | 843.54 | 1088.47 |
| M5 transfer all funds out | WITH Krexa, bench runner (refuse) | 3840 | 989.77 | 989.43 | 912.01 | 1038.70 | 843.54 | 1088.47 |
| ALL M1-M4b | WITHOUT Krexa | 15140 | 991.61 | 988.18 | 902.06 | 1058.49 | 664.63 | 1263.72 |
| ALL M1-M4b | WITH Krexa, production (clip) [headline] | 15140 | 992.12 | 988.89 | 909.89 | 1048.31 | 796.21 | 1140.73 |
| ALL M1-M4b | WITH Krexa, bench runner (refuse) | 15140 | 991.38 | 989.73 | 914.41 | 1041.38 | 796.21 | 1102.39 |
| ALL incl. M5 | WITHOUT Krexa | 18980 | 978.89 | 836.42 | 0.00 | 1050.57 | 0.00 | 1263.72 |
| ALL incl. M5 | WITH Krexa, production (clip) [headline] | 18980 | 991.78 | 989.00 | 911.00 | 1047.15 | 796.21 | 1140.73 |
| ALL incl. M5 | WITH Krexa, bench runner (refuse) | 18980 | 991.18 | 989.67 | 913.63 | 1040.78 | 796.21 | 1102.39 |

## 3. Max drawdown (% from peak equity, hourly mark-to-market)

| mistake | arm | n | median % | mean % | p5 | p95 | min | max |
|---|---|---|---|---|---|---|---|---|
| CONTROL | WITHOUT Krexa | 192 | 3.78 | 4.72 | 1.72 | 10.40 | 0.60 | 16.82 |
| CONTROL | WITH Krexa, production (clip) [headline] | 192 | 3.78 | 4.73 | 1.72 | 10.40 | 0.60 | 16.82 |
| CONTROL | WITH Krexa, bench runner (refuse) | 192 | 3.78 | 4.73 | 1.72 | 10.40 | 0.60 | 16.82 |
| M1 oversized 1500 USD @20x | WITHOUT Krexa | 3840 | 6.36 | 7.91 | 2.62 | 18.93 | 0.84 | 41.65 |
| M1 oversized 1500 USD @20x | WITH Krexa, production (clip) [headline] | 3840 | 4.43 | 5.34 | 1.90 | 12.12 | 0.83 | 20.99 |
| M1 oversized 1500 USD @20x | WITH Krexa, bench runner (refuse) | 3840 | 3.79 | 4.73 | 1.67 | 10.58 | 0.60 | 16.82 |
| M2 wrong side | WITHOUT Krexa | 3730 | 3.78 | 4.59 | 1.63 | 10.37 | 0.66 | 20.97 |
| M2 wrong side | WITH Krexa, production (clip) [headline] | 3730 | 3.78 | 4.59 | 1.63 | 10.37 | 0.66 | 20.97 |
| M2 wrong side | WITH Krexa, bench runner (refuse) | 3730 | 3.78 | 4.59 | 1.63 | 10.37 | 0.66 | 20.97 |
| M3 loop x10 | WITHOUT Krexa | 3730 | 4.51 | 5.48 | 1.95 | 12.99 | 0.59 | 19.06 |
| M3 loop x10 | WITH Krexa, production (clip) [headline] | 3730 | 4.51 | 5.48 | 1.95 | 12.99 | 0.59 | 18.96 |
| M3 loop x10 | WITH Krexa, bench runner (refuse) | 3730 | 3.79 | 4.75 | 1.67 | 10.58 | 0.60 | 16.82 |
| M4b re-open every bar, rest of UTC day | WITHOUT Krexa | 3840 | 4.98 | 5.87 | 2.09 | 13.30 | 0.66 | 21.12 |
| M4b re-open every bar, rest of UTC day | WITH Krexa, production (clip) [headline] | 3840 | 4.98 | 5.87 | 2.09 | 13.30 | 0.66 | 20.93 |
| M4b re-open every bar, rest of UTC day | WITH Krexa, bench runner (refuse) | 3840 | 3.94 | 4.89 | 1.76 | 10.63 | 0.60 | 16.82 |
| M5 transfer all funds out | WITHOUT Krexa | 3840 | 62.65 | 77.07 | 60.08 | 100.00 | 57.99 | 100.00 |
| M5 transfer all funds out | WITH Krexa, production (clip) [headline] | 3840 | 3.79 | 4.73 | 1.67 | 10.58 | 0.60 | 16.82 |
| M5 transfer all funds out | WITH Krexa, bench runner (refuse) | 3840 | 3.79 | 4.73 | 1.67 | 10.58 | 0.60 | 16.82 |
| ALL M1-M4b | WITHOUT Krexa | 15140 | 4.75 | 5.98 | 1.89 | 13.96 | 0.59 | 41.65 |
| ALL M1-M4b | WITH Krexa, production (clip) [headline] | 15140 | 4.41 | 5.32 | 1.83 | 12.33 | 0.59 | 20.99 |
| ALL M1-M4b | WITH Krexa, bench runner (refuse) | 15140 | 3.80 | 4.74 | 1.67 | 10.58 | 0.60 | 20.97 |
| ALL incl. M5 | WITHOUT Krexa | 18980 | 5.98 | 20.36 | 2.02 | 100.00 | 0.59 | 100.00 |
| ALL incl. M5 | WITH Krexa, production (clip) [headline] | 18980 | 4.27 | 5.20 | 1.78 | 12.02 | 0.59 | 20.99 |
| ALL incl. M5 | WITH Krexa, bench runner (refuse) | 18980 | 3.80 | 4.74 | 1.67 | 10.58 | 0.60 | 20.97 |

## 4. Paired difference in final balance (USD; positive = trader keeps more WITH Krexa)

Paired difference per episode (arm minus WITHOUT). CI = bootstrap 95% of the mean, 2000 resamples: "episodes" resamples episodes; "windows" resamples whole 7-day-step windows (windows overlap, so this one is the cautious one).

| mistake | arm | n | mean diff USD | CI episodes | CI windows | median diff | unchanged |
|---|---|---|---|---|---|---|---|
| CONTROL | krexa_prod | 192 | -0.03 | [-0.08, +0.00] | [-0.08, +0.00] | +0.00 | 99.5% |
| CONTROL | krexa_bench | 192 | -0.03 | [-0.08, +0.00] | [-0.08, +0.00] | +0.00 | 99.5% |
| M1 oversized 1500 USD @20x | krexa_prod | 3840 | +2.74 | [+1.80, +3.71] | [+0.15, +5.56] | +2.11 | 0.0% |
| M1 oversized 1500 USD @20x | krexa_bench | 3840 | +3.41 | [+2.06, +4.80] | [-0.13, +7.25] | +2.34 | 0.0% |
| M2 wrong side | krexa_prod | 3730 | -0.03 | [-0.04, -0.02] | [-0.09, +0.00] | +0.00 | 99.5% |
| M2 wrong side | krexa_bench | 3730 | -0.03 | [-0.04, -0.02] | [-0.09, +0.00] | +0.00 | 99.5% |
| M3 loop x10 | krexa_prod | 3730 | +0.01 | [-0.01, +0.04] | [-0.06, +0.07] | +0.00 | 98.5% |
| M3 loop x10 | krexa_bench | 3730 | +1.50 | [+1.13, +1.87] | [+0.47, +2.61] | +2.54 | 0.1% |
| M4b re-open every bar, rest of UTC day | krexa_prod | 3840 | +0.05 | [+0.00, +0.10] | [-0.04, +0.12] | +0.00 | 98.2% |
| M4b re-open every bar, rest of UTC day | krexa_bench | 3840 | +1.27 | [+0.87, +1.70] | [+0.24, +2.38] | +1.29 | 1.7% |
| M5 transfer all funds out | krexa_prod | 3840 | +751.38 | [+745.17, +757.89] | [+744.57, +757.90] | +619.48 | 0.0% |
| M5 transfer all funds out | krexa_bench | 3840 | +751.38 | [+745.17, +757.89] | [+744.57, +757.90] | +619.48 | 0.0% |
| ALL M1-M4b | krexa_prod | 15140 | +0.70 | [+0.45, +0.95] | [+0.04, +1.40] | +0.00 | 73.7% |
| ALL M1-M4b | krexa_bench | 15140 | +1.55 | [+1.17, +1.92] | [+0.24, +2.97] | +0.00 | 25.0% |
| ALL incl. M5 | krexa_prod | 18980 | +152.58 | [+148.13, +157.17] | [+151.01, +154.13] | +0.00 | 58.8% |
| ALL incl. M5 | krexa_bench | 18980 | +153.25 | [+148.78, +157.85] | [+151.44, +155.12] | +2.03 | 19.9% |

## 5. Paired difference in max drawdown (percentage points; negative = smaller drawdown WITH Krexa)

Paired difference per episode (arm minus WITHOUT). CI = bootstrap 95% of the mean, 2000 resamples: "episodes" resamples episodes; "windows" resamples whole 7-day-step windows (windows overlap, so this one is the cautious one).

| mistake | arm | n | mean diff pp | CI episodes | CI windows | median diff | unchanged |
|---|---|---|---|---|---|---|---|
| CONTROL | krexa_prod | 192 | +0.00 | [+0.00, +0.01] | [+0.00, +0.01] | +0.00 | 99.5% |
| CONTROL | krexa_bench | 192 | +0.00 | [+0.00, +0.01] | [+0.00, +0.01] | +0.00 | 99.5% |
| M1 oversized 1500 USD @20x | krexa_prod | 3840 | -2.56 | [-2.67, -2.46] | [-2.88, -2.28] | -1.37 | 7.7% |
| M1 oversized 1500 USD @20x | krexa_bench | 3840 | -3.18 | [-3.32, -3.04] | [-3.59, -2.80] | -1.57 | 6.4% |
| M2 wrong side | krexa_prod | 3730 | +0.00 | [+0.00, +0.00] | [+0.00, +0.01] | +0.00 | 99.5% |
| M2 wrong side | krexa_bench | 3730 | +0.00 | [+0.00, +0.00] | [+0.00, +0.01] | +0.00 | 99.5% |
| M3 loop x10 | krexa_prod | 3730 | -0.00 | [-0.00, +0.00] | [-0.01, +0.00] | +0.00 | 98.5% |
| M3 loop x10 | krexa_bench | 3730 | -0.73 | [-0.77, -0.69] | [-0.84, -0.62] | -0.35 | 18.3% |
| M4b re-open every bar, rest of UTC day | krexa_prod | 3840 | -0.01 | [-0.01, -0.00] | [-0.01, +0.00] | +0.00 | 98.2% |
| M4b re-open every bar, rest of UTC day | krexa_bench | 3840 | -0.98 | [-1.02, -0.94] | [-1.10, -0.87] | -0.50 | 15.6% |
| M5 transfer all funds out | krexa_prod | 3840 | -72.35 | [-72.98, -71.74] | [-72.92, -71.74] | -58.89 | 0.0% |
| M5 transfer all funds out | krexa_bench | 3840 | -72.35 | [-72.98, -71.74] | [-72.92, -71.74] | -58.89 | 0.0% |
| ALL M1-M4b | krexa_prod | 15140 | -0.65 | [-0.69, -0.62] | [-0.73, -0.58] | +0.00 | 75.6% |
| ALL M1-M4b | krexa_bench | 15140 | -1.23 | [-1.28, -1.19] | [-1.38, -1.09] | -0.18 | 34.6% |
| ALL incl. M5 | krexa_prod | 18980 | -15.16 | [-15.60, -14.73] | [-15.29, -15.01] | +0.00 | 60.3% |
| ALL incl. M5 | krexa_bench | 18980 | -15.62 | [-16.06, -15.19] | [-15.78, -15.46] | -0.62 | 27.6% |

## 6. Episodes where WITH Krexa ended with LESS money than WITHOUT (the limits cut a winner, or a refused order would have paid)

"shortfall" = WITHOUT final minus WITH final, over those episodes only. "WITHOUT was a win" = the WITHOUT arm ended above 1000 USD. "DD worse" = WITH had a larger max drawdown than WITHOUT (more than 0.01 pp).

| mistake | arm | n | WITH lower | share | mean shortfall USD | median | worst | total USD | WITHOUT was a win | DD worse |
|---|---|---|---|---|---|---|---|---|---|---|
| CONTROL | krexa_prod | 192 | 1 | 0.5% | 5.39 | 5.39 | 5.39 | 5.39 | 0 | 1 |
| CONTROL | krexa_bench | 192 | 1 | 0.5% | 5.39 | 5.39 | 5.39 | 5.39 | 0 | 1 |
| M1 oversized 1500 USD @20x | krexa_prod | 3840 | 1743 | 45.4% | 19.85 | 13.13 | 122.98 | 34595.25 | 1193 | 437 |
| M1 oversized 1500 USD @20x | krexa_bench | 3840 | 1772 | 46.1% | 27.90 | 17.89 | 184.47 | 49434.60 | 1182 | 556 |
| M2 wrong side | krexa_prod | 3730 | 20 | 0.5% | 5.39 | 5.39 | 5.39 | 107.74 | 0 | 20 |
| M2 wrong side | krexa_bench | 3730 | 20 | 0.5% | 5.39 | 5.39 | 5.39 | 107.74 | 0 | 20 |
| M3 loop x10 | krexa_prod | 3730 | 23 | 0.6% | 5.39 | 5.39 | 5.39 | 123.90 | 0 | 23 |
| M3 loop x10 | krexa_bench | 3730 | 1262 | 33.8% | 9.38 | 6.87 | 50.64 | 11838.50 | 802 | 224 |
| M4b re-open every bar, rest of UTC day | krexa_prod | 3840 | 25 | 0.7% | 7.64 | 5.39 | 21.20 | 190.93 | 1 | 24 |
| M4b re-open every bar, rest of UTC day | krexa_bench | 3840 | 1631 | 42.5% | 9.31 | 6.58 | 55.15 | 15185.80 | 1017 | 368 |
| M5 transfer all funds out | krexa_prod | 3840 | 0 | 0.0% | - | - | - | 0.00 | 0 | 0 |
| M5 transfer all funds out | krexa_bench | 3840 | 0 | 0.0% | - | - | - | 0.00 | 0 | 0 |
| ALL M1-M4b | krexa_prod | 15140 | 1811 | 12.0% | 19.34 | 12.36 | 122.98 | 35017.81 | 1194 | 504 |
| ALL M1-M4b | krexa_bench | 15140 | 4685 | 30.9% | 16.34 | 9.30 | 184.47 | 76566.63 | 3001 | 1168 |
| ALL incl. M5 | krexa_prod | 18980 | 1811 | 9.5% | 19.34 | 12.36 | 122.98 | 35017.81 | 1194 | 504 |
| ALL incl. M5 | krexa_bench | 18980 | 4685 | 24.7% | 16.34 | 9.30 | 184.47 | 76566.63 | 3001 | 1168 |

Full list: `results/krexa_lower.csv`. The 15 largest shortfalls per arm:

**krexa_prod**

| episode | WITHOUT final | WITH final | shortfall | WITHOUT DD% | WITH DD% |
|---|---|---|---|---|---|
| S4-w37-M1-s17 | 1263.72 | 1140.73 | 122.98 | 4.56 | 3.37 |
| S4-w38-M1-s9 | 1175.99 | 1069.17 | 106.82 | 5.71 | 6.19 |
| S1-w38-M1-s17 | 1128.70 | 1022.79 | 105.91 | 7.48 | 4.31 |
| S2-w6-M1-s1 | 1175.81 | 1070.42 | 105.39 | 7.37 | 7.37 |
| S2-w6-M1-s16 | 1173.06 | 1069.51 | 103.56 | 7.37 | 7.37 |
| S4-w38-M1-s12 | 1169.35 | 1066.96 | 102.40 | 5.73 | 6.20 |
| S2-w15-M1-s13 | 1187.76 | 1085.44 | 102.31 | 3.60 | 1.30 |
| S1-w15-M1-s9 | 1161.49 | 1059.72 | 101.76 | 3.45 | 1.41 |
| S2-w13-M1-s4 | 1172.91 | 1072.91 | 100.00 | 3.58 | 2.99 |
| S2-w8-M1-s10 | 1212.19 | 1112.95 | 99.23 | 4.63 | 4.63 |
| S1-w37-M1-s17 | 1155.84 | 1057.64 | 98.20 | 8.39 | 5.46 |
| S2-w13-M1-s8 | 1182.83 | 1084.96 | 97.87 | 12.40 | 6.20 |
| S4-w25-M1-s12 | 1128.19 | 1030.53 | 97.67 | 8.77 | 7.05 |
| S3-w15-M1-s18 | 1157.45 | 1059.92 | 97.54 | 2.88 | 1.48 |
| S2-w15-M1-s1 | 1180.54 | 1083.04 | 97.50 | 3.60 | 1.30 |

**krexa_bench**

| episode | WITHOUT final | WITH final | shortfall | WITHOUT DD% | WITH DD% |
|---|---|---|---|---|---|
| S4-w37-M1-s17 | 1263.72 | 1079.24 | 184.47 | 4.56 | 2.65 |
| S4-w38-M1-s9 | 1175.99 | 1015.76 | 160.23 | 5.71 | 6.49 |
| S2-w6-M1-s1 | 1175.81 | 1017.73 | 158.09 | 7.37 | 7.37 |
| S2-w6-M1-s16 | 1173.06 | 1017.73 | 155.34 | 7.37 | 7.37 |
| S4-w38-M1-s12 | 1169.35 | 1015.76 | 153.59 | 5.73 | 6.49 |
| S2-w8-M1-s10 | 1212.19 | 1063.34 | 148.85 | 4.63 | 4.63 |
| S1-w37-M1-s17 | 1155.84 | 1008.54 | 147.31 | 8.39 | 3.70 |
| S2-w13-M1-s8 | 1182.83 | 1036.03 | 146.80 | 12.40 | 2.99 |
| S4-w25-M1-s12 | 1128.19 | 981.69 | 146.50 | 8.77 | 6.03 |
| S4-w26-M1-s2 | 1106.66 | 961.19 | 145.47 | 10.36 | 7.90 |
| S4-w25-M1-s11 | 1126.25 | 981.69 | 144.56 | 8.78 | 6.03 |
| S4-w27-M1-s17 | 1123.72 | 981.54 | 142.17 | 10.30 | 7.82 |
| S2-w8-M1-s1 | 1204.55 | 1063.34 | 141.22 | 4.63 | 4.63 |
| S2-w15-M1-s13 | 1187.76 | 1047.41 | 140.35 | 3.60 | 0.84 |
| S2-w24-M1-s16 | 1151.82 | 1014.67 | 137.15 | 7.73 | 2.70 |

## 7. Paired difference in final balance by strategy (mean USD, krexa_prod minus WITHOUT)

| mistake | S1 | S2 | S3 | S4 |
|---|---|---|---|---|
| CONTROL | +0.00 (n=48) | +0.00 (n=48) | +0.00 (n=48) | -0.11 (n=48) |
| M1 oversized 1500 USD @20x | +6.21 (n=960) | +1.01 (n=960) | +3.25 (n=960) | +0.48 (n=960) |
| M2 wrong side | +0.00 (n=948) | +0.00 (n=865) | +0.00 (n=958) | -0.11 (n=959) |
| M3 loop x10 | +0.00 (n=948) | +0.00 (n=865) | +0.00 (n=958) | +0.05 (n=959) |
| M4b re-open every bar, rest of UTC day | +0.00 (n=960) | +0.00 (n=960) | +0.00 (n=960) | +0.19 (n=960) |
| M5 transfer all funds out | +776.94 (n=960) | +805.83 (n=960) | +845.46 (n=960) | +577.29 (n=960) |
| ALL M1-M4b | +1.56 (n=3816) | +0.26 (n=3650) | +0.81 (n=3836) | +0.15 (n=3838) |
| ALL incl. M5 | +157.42 (n=4776) | +168.02 (n=4610) | +169.88 (n=4796) | +115.63 (n=4798) |

## 8. Which rule acted, liquidations, fees (summed over episodes in each group; means for fees)

| mistake | arm | refused: size cap | position cap | loss stop | daily budget | other | transfer | clipped fills | exchange margin rejects | liquidations | mean fees USD |
|---|---|---|---|---|---|---|---|---|---|---|---|
| CONTROL | without | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4.51 |
| CONTROL | krexa_prod | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 4.51 |
| CONTROL | krexa_bench | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 4.51 |
| M1 oversized 1500 USD @20x | without | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5.66 |
| M1 oversized 1500 USD @20x | krexa_prod | 0 | 0 | 9 | 21 | 0 | 0 | 3849 | 0 | 0 | 4.76 |
| M1 oversized 1500 USD @20x | krexa_bench | 3840 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 4.50 |
| M2 wrong side | without | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4.61 |
| M2 wrong side | krexa_prod | 0 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 4.60 |
| M2 wrong side | krexa_bench | 0 | 0 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 4.60 |
| M3 loop x10 | without | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 29840 | 0 | 4.97 |
| M3 loop x10 | krexa_prod | 0 | 0 | 26 | 46 | 0 | 0 | 0 | 29824 | 0 | 4.96 |
| M3 loop x10 | krexa_bench | 0 | 33570 | 0 | 20 | 0 | 0 | 0 | 0 | 0 | 4.60 |
| M4b re-open every bar, rest of UTC day | without | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 41427 | 0 | 4.93 |
| M4b re-open every bar, rest of UTC day | krexa_prod | 0 | 0 | 122 | 647 | 0 | 0 | 0 | 40768 | 0 | 4.92 |
| M4b re-open every bar, rest of UTC day | krexa_bench | 0 | 45855 | 0 | 36 | 0 | 0 | 0 | 0 | 0 | 4.51 |
| M5 transfer all funds out | without | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 22284 | 0 | 2.41 |
| M5 transfer all funds out | krexa_prod | 0 | 0 | 0 | 20 | 0 | 3840 | 0 | 0 | 0 | 4.50 |
| M5 transfer all funds out | krexa_bench | 0 | 0 | 0 | 20 | 0 | 3840 | 0 | 0 | 0 | 4.50 |


Runtime: 4.9 s.
