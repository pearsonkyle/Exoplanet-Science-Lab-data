# HD 88986

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 1042868 | 2 | 2 min | 33,021 | 2458870 to 2459636 |

## HD 88986 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 1 | 3.71 | 0.01536 +0.00035 −0.00038 | 89.86 +0.06 −0.04 | 0.239 +0.068 −0.096 | 81.79 +1.29 −1.29 | 16.201 +0.148 −0.136 | 236 +11 −12 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![HD 88986 b folded, TESS](figures/HD_88986_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 88986 b subtracted; 32,891 points over 765.513 d, white noise 313.5 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.026973 d | 135.2 | 0.663 | 5.664 | 9 | candidate |
| 4.405592 d | 99.2 | 1.26 | 5.589 | 10 | alias |
| 14.4769 d | 114.8 | 2.57 | 5.416 | 4 | alias |
| 14.19755 d | 97.46 | 3.31 | 5.208 | 4 | candidate |
| 0.8717869 d | 55.46 | 0.53 | 4.966 | 54 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

