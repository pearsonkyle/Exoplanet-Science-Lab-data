# K2-3

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 173103335 | 3 | 2 min | 47,014 | 2459527 to 2460285 |
| K2 | ktwo201367065 | 1 | 29 min | 3,258 | 2456810 to 2456890 |

## K2-3 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 4.66 | 0.03663 +0.00117 −0.00128 | 89.44 +0.30 −0.24 | 0.295 +0.111 −0.156 | 29.71 +0.91 −1.13 | 2.595 +0.047 −0.047 | 1342 +87 −92 | ok, 6 windows |
| K2 | 7 | 7 | 4.29 | 0.03357 +0.00081 −0.00093 | 89.28 +0.30 −0.22 | 0.375 +0.097 −0.151 | 29.58 +1.16 −1.03 | 2.518 +0.070 −0.063 | 1127 +55 −62 | ok, 7 windows |

**All missions on one line:** 13 times over 9.5 yr; T0 2457959.647807 ± 0.001010, P 10.05466779 ± 7.0e-6 d; χ²ᵣ 1.528, scatter 7.474 min (median error 4.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): -392.3 ± 977 ms/yr (ΔBIC 2.319).

![O − C of K2-3 b](figures/K2-3_b_oc.svg)

![K2-3 b folded, TESS](figures/K2-3_b_tess_fold.svg)

![K2-3 b folded, K2](figures/K2-3_b_k2_fold.svg)

## K2-3 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.92) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 7.59 | 0.02523 +0.00080 −0.00092 | 89.57 +0.18 −0.12 | 0.404 +0.104 −0.164 | 53.85 +2.05 −1.90 | 3.285 +0.121 −0.117 | 636 +41 −46 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.92; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2456861.571822 ± 0.009780, P 24.64480263 ± 7.0e-3 d; χ²ᵣ 21.1, scatter 44.42 min (median error 7.59 min). No flag.

![O − C of K2-3 c](figures/K2-3_c_oc.svg)

![K2-3 c folded, K2](figures/K2-3_c_k2_fold.svg)

## K2-3 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| K2 | 2 | 2 | 9.19 | 0.02445 +0.00088 −0.00087 | 89.82 +0.12 −0.13 | 0.248 +0.165 −0.167 | 79.24 +2.62 −2.66 | 4.212 +0.175 −0.188 | 598 +44 −42 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-3 d folded, K2](figures/K2-3_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-3 b, K2-3 c, K2-3 d subtracted; 46,854 points over 758.931 d, white noise 1520 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.24527 d | 1650 | 1.37 | 8.689 | 2 | unstable (single event: one transit carries 82% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (2222 and 1071 ppm): an eclipsing binary at 86.4905 d?) |
| 19.58728 d | 956.6 | 1.78 | 8.237 | 4 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 38, 6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (364 and 1579 ppm): an eclipsing binary at 39.1746 d?) |
| 19.39131 d | 987 | 1.77 | 8.193 | 4 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 39, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (1407 and 556 ppm): an eclipsing binary at 38.7826 d?) |
| 18.91392 d | 991.8 | 1.61 | 7.86 | 4 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 40, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.4σ; odd/even depths differ by 5.6σ (324 and 1736 ppm): an eclipsing binary at 37.8278 d?) |
| 16.97118 d | 806 | 1.69 | 7.568 | 5 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 44, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (289 and 1182 ppm): an eclipsing binary at 33.9424 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-3 b, K2-3 c, K2-3 d subtracted; 3,133 points over 79.8475 d, white noise 118.6 ppm; periods 0.5 to 39.924 d; the periodogram's noise floor is SNR 10.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.06936 d | 6108 | 4.35 | 64.99 | 1 | threshold (1 transit with data; odd/even depths differ by 44.1σ (6207 and 104 ppm): an eclipsing binary at 72.1387 d?) |
| 37.66547 d | 7008 | 1.82 | 54.89 | 1 | alias (1 transit with data) |
| 28.34682 d | 6944 | 1.87 | 54.58 | 1 | alias (1 transit with data) |
| 32.37383 d | 5296 | 3.04 | 53.76 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -22.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.9σ; odd/even depths differ by 47.6σ (6545 and 86 ppm): an eclipsing binary at 64.7477 d?) |
| 29.42837 d | 3151 | 5.23 | 48.21 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -32.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 44.1σ; odd/even depths differ by 52.5σ (5921 and 41 ppm): an eclipsing binary at 58.8567 d?) |

![Periodogram, K2](figures/residual_k2.svg)

