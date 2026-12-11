# K2-295

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 610976842 | 3 | 10 min, 3 min | 17,165 | 2459448 to 2460234 |
| K2 | ktwo220501947 | 1 | 29 min | 3,228 | 2457393 to 2457471 |

## K2-295 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 15 | 3.47 | 0.13064 +0.00243 −0.00255 | 89.26 +0.52 −0.59 | 0.177 +0.131 −0.124 | 13.66 +0.31 −0.33 | 2.505 +0.037 −0.039 | 17068 +641 −659 | ok, 15 windows |
| K2 | 19 | 19 | 0.282 | 0.13224 +0.00145 −0.00173 | 88.62 +0.40 −0.29 | 0.319 +0.059 −0.089 | 13.27 +0.29 −0.25 | 2.522 +0.011 −0.011 | 17489 +387 −454 | ok, 19 windows |

**All missions on one line:** 34 times over 7.8 yr; T0 2457451.762396 ± 0.000059, P 4.02488793 ± 1.3e-6 d; χ²ᵣ 1.721, scatter 3.188 min (median error 1.31 min). No flag.

No period stands out in the O − C.

Period change (not significant): -100.4 ± 179 ms/yr (ΔBIC 2.983).

![O − C of K2-295 b](figures/K2-295_b_oc.svg)

![K2-295 b folded, TESS](figures/K2-295_b_tess_fold.svg)

![K2-295 b folded, K2](figures/K2-295_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-295 b subtracted; 17,018 points over 786.094 d, white noise 4560 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 77.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.89562 d | 532000 | 0.76 | 211.8 | 1 | alias (1 transit with data; secondary eclipse at phase 0.985, 50018 ppm (SNR 47.5): the planet's dayside, or an eclipsing binary) |
| 45.81476 d | 270100 | 0.871 | 161.1 | 2 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 0, 6.3σ; another planet's transit or a gap's edge?)) |
| 24.89555 d | 242600 | 0.946 | 156.7 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 109.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.995, 54% of the transit's depth (SNR 82.8): a companion that bright is a star (eclipsing binary)) |
| 13.14202 d | 135100 | 0.979 | 135.2 | 5 | threshold (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 10199.4; odd/even depths differ by 124.3σ; odd/even depths differ by 111.1σ (33281 and 253144 ppm): an eclipsing binary at 26.2840 d?; secondary eclipse at phase 0.984, 28% of the transit's depth (SNR 39.8): a companion that bright is a star (eclipsing binary)) |
| 20.51766 d | 146600 | 0.962 | 119.4 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 150.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 89.6σ; odd/even depths differ by 98.0σ (228559 and 1044 ppm): an eclipsing binary at 41.0353 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-295 b subtracted; 3,136 points over 77.7836 d, white noise 182.4 ppm; periods 0.5 to 38.892 d; the periodogram's noise floor is SNR 7.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.74358 d | 4678 | 2.28 | 32.05 | 1 | alias (1 transit with data) |
| 27.30481 d | 4578 | 2.45 | 31.96 | 1 | alias (1 transit with data) |
| 35.1753 d | 4952 | 1.81 | 31.94 | 1 | threshold (1 transit with data) |
| 25.36679 d | 4452 | 2.39 | 31.57 | 1 | alias (1 transit with data) |
| 19.74589 d | 3498 | 2.28 | 31.56 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, -6.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

