# CoRoT-28

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 106352250 | 1 | 2 min | 11,924 | 2460480 to 2460506 |

## CoRoT-28 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 8.58) | — | 0.06263 +0.00533 −0.00486 | 85.34 +1.69 −1.53 | 0.591 +0.157 −0.188 | 7.28 +0.58 −0.57 | 4.915 +0.328 −0.666 | 3923 +696 −585 | ok, 4 windows |

TESS: too shallow to time transit by transit; all 5 transits folded at one period: T0 2460495.42451 ± 0.00594, P 5.2209537 ± 0.00407 d, 3220 ppm in the fold.

**Timing:** no transit could be timed one by one.

![CoRoT-28 b folded, TESS](figures/CoRoT-28_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-28 b subtracted; 11,833 points over 26.4055 d, white noise 6991 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.872146 d | 3589 | 0.612 | 4.804 | 8 | candidate |
| 1.468242 d | 2490 | 0.866 | 4.69 | 11 | alias |
| 1.098068 d | 2654 | 0.541 | 4.608 | 15 | candidate |
| 2.312153 d | 4113 | 0.424 | 4.594 | 8 | candidate |
| 0.9362923 d | 2020 | 0.75 | 4.34 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

