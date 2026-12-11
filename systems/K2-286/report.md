# K2-286

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo249889081 | 1 | 29 min | 3,714 | 2457989 to 2458077 |

## K2-286 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 3 | 3 | 2.97 | 0.03196 +0.00073 −0.00074 | 89.39 +0.07 −0.07 | 0.569 +0.048 −0.054 | 53.31 +1.73 −1.81 | 3.372 +0.089 −0.072 | 1021 +47 −47 | ok, 3 windows |

**All missions on one line:** 3 times over 0.1 yr; T0 2458037.787847 ± 0.001470, P 27.36986083 ± 2.3e-3 d; χ²ᵣ 0.1164, scatter 1.416 min (median error 2.97 min). No flag.

![O − C of K2-286 b](figures/K2-286_b_oc.svg)

![K2-286 b folded, K2](figures/K2-286_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-286 b subtracted; 3,593 points over 87.816 d, white noise 106.6 ppm; periods 0.5 to 43.908 d; the periodogram's noise floor is SNR 4.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.1289 d | 1335 | 3.59 | 16.13 | 1 | alias (1 transit with data; odd/even depths differ by 9.0σ (195 and 1339 ppm): an eclipsing binary at 66.2578 d?) |
| 29.4847 d | 1476 | 2.93 | 15.65 | 1 | unstable (1 transit with data) |
| 35.21869 d | 1236 | 1.93 | 14.6 | 2 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 2, -3.7σ; another planet's transit or a gap's edge?)) |
| 31.73186 d | 1947 | 0.87 | 13.91 | 0 |  (0 transits with data) |
| 24.6337 d | 1146 | 2.2 | 13.68 | 2 | unstable (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 2, -4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ (-9 and 1162 ppm): an eclipsing binary at 49.2674 d?) |

![Periodogram, K2](figures/residual_k2.svg)

