# CoRoT-10

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405010127 | 2 | 2 min | 24,253 | 2459770 to 2460533 |

## CoRoT-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 5.98 | 0.22088 +0.10260 −0.06902 | 88.15 +0.27 −0.27 | 0.993 +0.127 −0.121 | 28.52 +1.83 −1.81 | 3.273 +0.211 −0.221 | 48787 +55852 −25727 | ok, 2 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** 2 times: too few for a line.

![CoRoT-10 b folded, TESS](figures/CoRoT-10_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-10 b subtracted; 24,084 points over 763.235 d, white noise 18200 ppm; periods 0.5 to 25.507 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9165159 d | 3266 | 1.46 | 6.051 | 37 | candidate |
| 2.563778 d | 5635 | 1.37 | 6.044 | 13 | candidate |
| 1.28406 d | 3245 | 1.84 | 5.881 | 27 | candidate |
| 3.117774 d | 7207 | 1 | 5.842 | 11 | candidate |
| 0.8856817 d | 5433 | 0.504 | 5.784 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

