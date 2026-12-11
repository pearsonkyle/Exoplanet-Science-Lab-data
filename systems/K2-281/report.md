# K2-281

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 380884458 | 2 | 2 min | 27,803 | 2459448 to 2460233 |
| K2 | ktwo220522262 | 1 | 29 min | 3,297 | 2457393 to 2457471 |

## K2-281 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | folded (SNR 12) | — | 0.10938 +0.00541 −0.00616 | 88.42 +0.28 −0.16 | 0.603 +0.063 −0.104 | 21.89 +0.40 −0.40 | 2.833 +0.155 −0.128 | 11964 +1214 −1310 | ok, 6 windows |
| K2 | 9 | 9 | 1.08 | 0.10611 +0.00100 −0.00122 | 88.47 +0.09 −0.08 | 0.585 +0.024 −0.025 | 21.96 +0.36 −0.37 | 2.840 +0.029 −0.028 | 11260 +214 −258 | ok, 9 windows |

TESS: too shallow to time transit by transit; all 6 transits folded at one period: T0 2459843.85693 ± 0.00187, P 8.6879705 ± 0.0000716 d, 11100 ppm in the fold.

**All missions on one line:** 9 times over 0.2 yr; T0 2457437.320428 ± 0.000463, P 8.68786712 ± 1.6e-4 d; χ²ᵣ 3.992, scatter 3.034 min (median error 1.08 min). Flags: excess scatter.

![O − C of K2-281 b](figures/K2-281_b_oc.svg)

![K2-281 b folded, TESS](figures/K2-281_b_tess_fold.svg)

![K2-281 b folded, K2](figures/K2-281_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-281 b subtracted; 27,686 points over 785.109 d, white noise 16190 ppm; periods 0.5 to 28.188 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.623776 d | 6243 | 0.406 | 5.652 | 23 | candidate |
| 3.014292 d | 3158 | 2.52 | 5.639 | 14 | candidate |
| 1.737335 d | 5055 | 0.642 | 5.591 | 22 | alias |
| 0.8637222 d | 4743 | 0.33 | 5.411 | 45 | candidate |
| 1.098043 d | 4239 | 0.503 | 5.348 | 36 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-281 b subtracted; 3,200 points over 77.9266 d, white noise 361.2 ppm; periods 0.5 to 38.963 d; the periodogram's noise floor is SNR 3.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.8189 d | 905.2 | 11 | 13.18 | 4 | threshold (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 38.4; odd/even depths differ by 10.0σ; odd/even depths differ by 10.2σ (225 and 1654 ppm): an eclipsing binary at 39.6378 d?) |
| 34.80344 d | 3330 | 1.09 | 11.53 | 1 |  (1 transit with data) |
| 23.57484 d | 3708 | 0.742 | 11.33 | 0 |  (0 transits with data) |
| 13.33604 d | 1843 | 0.874 | 9.069 | 0 |  (0 transits with data) |
| 6.343211 d | 3576 | 0.196 | 8.622 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

