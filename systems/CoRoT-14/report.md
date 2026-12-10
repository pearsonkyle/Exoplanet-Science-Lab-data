# CoRoT-14

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 282706928 | 3 | 2 min | 45,405 | 2458468 to 2460689 |

## CoRoT-14 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | folded (SNR 7.22) | — | 0.11812 +0.08510 −0.02584 | 78.70 +1.89 −2.03 | 0.916 +0.126 −0.107 | 4.72 +0.34 −0.34 | 1.639 +0.188 −0.143 | 13953 +27347 −5436 | ok, 42 windows |

TESS: too shallow to time transit by transit; all 47 transits folded at one period: T0 2459578.04532 ± 0.00192, P 1.5121091 ± 0.00000452 d, 9740 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![CoRoT-14 b folded, TESS](figures/CoRoT-14_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-14 b subtracted; 45,248 points over 2220.61 d, white noise 46690 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.21453 d | 19210 | 2.64 | 6.246 | 4 | candidate |
| 0.6025954 d | 12680 | 0.224 | 6.218 | 106 | alias |
| 4.365824 d | 20250 | 0.564 | 6.131 | 16 | candidate |
| 0.8119425 d | 5444 | 1.33 | 5.562 | 78 | unstable |
| 1.120801 d | 9364 | 0.6 | 5.531 | 57 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

