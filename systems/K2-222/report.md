# K2-222

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257774438 | 3 | 2 min | 41,529 | 2459448 to 2460233 |
| K2 | ktwo220709978 | 1 | 29 min | 3,395 | 2457392 to 2457471 |

## K2-222 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 4 | 9.32 | 0.02008 +0.00093 −0.00102 | 88.65 +0.29 −0.24 | 0.567 +0.075 −0.107 | 23.91 +1.15 −0.99 | 4.163 +0.223 −0.186 | 403 +38 −40 | ok, 4 windows |
| K2 | 5 | 5 | 5.99 | 0.01902 +0.00040 −0.00043 | 88.82 +0.26 −0.22 | 0.493 +0.068 −0.092 | 23.96 +1.19 −1.10 | 4.373 +0.086 −0.081 | 362 +15 −16 | ok, 5 windows |

**All missions on one line:** 9 times over 7.8 yr; T0 2457829.949571 ± 0.001690, P 15.38891557 ± 2.8e-5 d; χ²ᵣ 1.881, scatter 10.83 min (median error 7.85 min). No flag.

Period change (not significant): -9680 ± 4870 ms/yr (ΔBIC -5.235).

![O − C of K2-222 b](figures/K2-222_b_oc.svg)

![K2-222 b folded, TESS](figures/K2-222_b_tess_fold.svg)

![K2-222 b folded, K2](figures/K2-222_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-222 b subtracted; 41,356 points over 785.067 d, white noise 635.9 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.1221 d | 587.9 | 2.22 | 8.796 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 34.69934 d | 586.5 | 2.22 | 8.784 | 2 | alias (single event: one transit carries 77% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (407 and 834 ppm): an eclipsing binary at 69.3987 d?) |
| 36.43481 d | 576.3 | 2.22 | 8.784 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 31.68262 d | 616.1 | 1.87 | 8.673 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 30.64935 d | 549.4 | 2.04 | 8.056 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 25, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (833 and 312 ppm): an eclipsing binary at 61.2987 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-222 b subtracted; 3,329 points over 78.4579 d, white noise 46.43 ppm; periods 0.5 to 39.229 d; the periodogram's noise floor is SNR 3.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.7968 d | 219.3 | 0.834 | 7.871 | 0 |  (0 transits with data) |
| 16.03306 d | 183.7 | 1.36 | 7.777 | 2 | alias |
| 30.29525 d | 266.6 | 1.56 | 7.619 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 11.35064 d | 184.7 | 0.949 | 7.52 | 0 |  (0 transits with data) |
| 22.69202 d | 232.6 | 1.41 | 7.271 | 2 | candidate (single event: one transit carries 69% of the SNR²) |

![Periodogram, K2](figures/residual_k2.svg)

