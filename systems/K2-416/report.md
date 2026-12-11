# K2-416

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301132473 | 2 | 2 min | 24,660 | 2459448 to 2460828 |
| K2 | ktwo246191231 | 1 | 29 min | 462 | 2458370 to 2458384 |

## K2-416 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| K2 | 1 | 1 | 6.45 | 0.05727 +0.06001 −0.01788 | 88.45 +0.33 −0.18 | 0.935 +0.095 −0.199 | 34.56 +1.04 −1.09 | 1.436 +0.673 −0.197 | 3280 +10475 −1729 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

![K2-416 b folded, K2](figures/K2-416_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-416 b subtracted; 24,531 points over 1380.68 d, white noise 6595 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.553167 d | 3809 | 1.08 | 6.245 | 5 | unstable |
| 9.926053 d | 6192 | 0.717 | 6.243 | 3 | unstable |
| 9.054387 d | 2970 | 1.51 | 5.905 | 5 | alias |
| 0.6520809 d | 1904 | 0.389 | 5.827 | 51 | candidate |
| 5.366557 d | 2975 | 1.22 | 5.681 | 6 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-416 b subtracted; 451 points over 14.6112 d, white noise 512 ppm; periods 0.5 to 6.1717 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.369152 d | 1475 | 2.54 | 5.373 | 3 | unstable (single event: one transit carries 65% of the SNR²) |
| 3.8871 d | 1563 | 1.93 | 4.74 | 1 |  (1 transit with data) |
| 1.877983 d | 923.1 | 2.39 | 4.516 | 4 | candidate (single event: one transit carries 72% of the SNR²) |
| 5.794176 d | 1753 | 2.4 | 4.373 | 1 |  (1 transit with data) |
| 1.797297 d | 1119 | 0.748 | 4.257 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

