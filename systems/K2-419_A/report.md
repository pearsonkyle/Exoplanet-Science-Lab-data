# K2-419 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 437054764 | 4 | 2 min | 61,524 | 2459500 to 2460286 |
| K2 | ktwo211509553 | 2 | 29 min, 59 s | 74,311 | 2457140 to 2458302 |

## K2-419 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 5.57 | 0.17811 +0.00574 −0.00599 | 89.62 +0.20 −0.16 | 0.315 +0.125 −0.160 | 47.97 +1.61 −1.61 | 3.653 +0.110 −0.093 | 31721 +2078 −2097 | ok, 4 windows |
| K2 | 4 | 4 | 1.19 | 0.18613 +0.00286 −0.00327 | 89.43 +0.09 −0.07 | 0.469 +0.048 −0.070 | 47.09 +1.27 −1.11 | 3.595 +0.036 −0.036 | 34643 +1073 −1205 | ok, 4 windows |

**All missions on one line:** 8 times over 8.4 yr; T0 2457884.320211 ± 0.000555, P 20.35849688 ± 1.9e-5 d; χ²ᵣ 3.157, scatter 4.506 min (median error 4.51 min). No flag.

Period change (not significant): -1211 ± 1400 ms/yr (ΔBIC -0.2805).

![O − C of K2-419 A b](figures/K2-419_A_b_oc.svg)

![K2-419 A b folded, TESS](figures/K2-419_A_b_tess_fold.svg)

![K2-419 A b folded, K2](figures/K2-419_A_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-419 A b subtracted; 61,308 points over 785.17 d, white noise 24430 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.669936 d | 4503 | 1.02 | 6.302 | 52 | candidate |
| 13.21747 d | 14710 | 0.598 | 6.118 | 8 | candidate |
| 1.207233 d | 6179 | 0.345 | 5.919 | 73 | candidate |
| 6.631828 d | 9145 | 0.85 | 5.9 | 14 | candidate |
| 3.342173 d | 9325 | 0.447 | 5.814 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-419 A b subtracted; 73,801 points over 1162.36 d, white noise 965.4 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 12.7. Listed: 42.7548 d (25770 ppm, SNR 52.87, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.7548 d | 25770 | 1.39 | 52.87 | 2 | threshold (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 26, 7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.8σ; odd/even depths differ by 16.9σ (19167 and 35999 ppm): an eclipsing binary at 85.5096 d?; odd/even transits offset by 4.4 min (5.1σ): an eccentric eclipsing binary at 85.5096 d?) |
| 45.6281 d | 18020 | 1.79 | 44.99 | 3 | threshold (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 480.0; odd/even depths differ by 22.9σ; odd/even depths differ by 23.0σ (11322 and 30655 ppm): an eclipsing binary at 91.2562 d?) |
| 38.40433 d | 24160 | 1.51 | 41.65 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 29, -16.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.4σ; odd/even depths differ by 15.2σ (11825 and 34356 ppm): an eclipsing binary at 76.8087 d?) |
| 21.37807 d | 13800 | 1.06 | 38.55 | 4 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 528.1; odd/even depths differ by 28.8σ; odd/even depths differ by 35.0σ (844 and 26090 ppm): an eclipsing binary at 42.7561 d?) |
| 40.38424 d | 24620 | 0.921 | 37.95 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 28, -9.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.3σ; odd/even depths differ by 31.1σ (41460 and 5978 ppm): an eclipsing binary at 80.7685 d?) |

![Periodogram, K2](figures/residual_k2.svg)

