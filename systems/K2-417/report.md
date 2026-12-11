# K2-417

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49592509 | 3 | 2 min, 3 min | 32,841 | 2459448 to 2460828 |
| K2 | ktwo245978988 | 1 | 29 min | 404 | 2458370 to 2458384 |

## K2-417 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | folded (SNR 12.8) | — | 0.05231 +0.00201 −0.00199 | 88.34 +0.12 −0.12 | 0.611 +0.041 −0.043 | 21.12 +0.21 −0.21 | 2.028 +0.064 −0.070 | 2736 +215 −204 | ok, 9 windows |
| K2 | 1 | 1 | 3.63 | 0.05190 +0.00254 −0.00241 | 88.81 +0.53 −0.36 | 0.439 +0.131 −0.196 | 21.10 +0.20 −0.21 | 2.264 +0.157 −0.163 | 2694 +270 −245 | ok, 1 window |

TESS: too shallow to time transit by transit; all 13 transits folded at one period: T0 2460137.44302 ± 0.00171, P 6.5348916 ± 0.000028 d, 2460 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-417 b folded, TESS](figures/K2-417_b_tess_fold.svg)

![K2-417 b folded, K2](figures/K2-417_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-417 b subtracted; 32,665 points over 1380.64 d, white noise 3778 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 5.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.64956 d | 2135 | 1.56 | 6.505 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 4.887794 d | 1714 | 0.778 | 6.21 | 11 | alias (single event: one transit carries 52% of the SNR²) |
| 38.82874 d | 2894 | 1.56 | 6.175 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 0.7195666 d | 689.2 | 0.691 | 6.091 | 75 | candidate |
| 5.238086 d | 1611 | 0.77 | 5.502 | 10 | unstable (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-417 b subtracted; 383 points over 14.5908 d, white noise 329.2 ppm; periods 0.5 to 4.8679 d; the periodogram's noise floor is SNR 2.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.084532 d | 9646 | 0.248 | 5.536 | 0 |  (0 transits with data) |
| 2.158722 d | 10170 | 0.185 | 5.504 | 0 |  (0 transits with data) |
| 1.779533 d | 9812 | 0.273 | 4.805 | 0 |  (0 transits with data) |
| 1.265516 d | 10020 | 0.404 | 4.684 | 0 |  (0 transits with data) |
| 1.759856 d | 9832 | 0.375 | 4.647 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

