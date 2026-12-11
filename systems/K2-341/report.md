# K2-341

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175290685 | 5 | 2 min, 3 min | 63,535 | 2459500 to 2461062 |
| K2 | ktwo211978988 | 2 | 29 min | 5,528 | 2457140 to 2458302 |

## K2-341 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 6.19 | 0.02663 +0.00078 −0.00080 | 89.35 +0.21 −0.18 | 0.456 +0.096 −0.134 | 40.30 +2.30 −2.20 | 6.373 +0.156 −0.149 | 709 +42 −42 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 3.1 yr; T0 2457700.995207 ± 0.002540, P 36.55266112 ± 1.7e-4 d; χ²ᵣ 0.06433, scatter 1.157 min (median error 6.19 min). No flag.

![O − C of K2-341 b](figures/K2-341_b_oc.svg)

![K2-341 b folded, K2](figures/K2-341_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-341 b subtracted; 63,300 points over 1561.84 d, white noise 3662 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.08279 d | 2595 | 0.637 | 5.877 | 5 | candidate (single event: one transit carries 66% of the SNR²) |
| 43.93842 d | 1215 | 3.53 | 5.783 | 4 | alias (single event: one transit carries 50% of the SNR²) |
| 4.526223 d | 1115 | 0.8 | 5.674 | 20 | candidate |
| 8.827996 d | 1259 | 1.47 | 5.634 | 9 | candidate |
| 7.826811 d | 791.1 | 2.6 | 5.415 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-341 b subtracted; 5,409 points over 1162.24 d, white noise 110.6 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.79856 d | 807.8 | 2.93 | 11.5 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 65.11638 d | 807.3 | 2.93 | 11.49 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 69.18615 d | 801.8 | 2.93 | 11.46 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 50.31693 d | 739.6 | 1.26 | 11.16 | 1 |  (1 transit with data) |
| 48.80953 d | 371.2 | 5.73 | 9.949 | 3 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 23, 3.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

