# K2-117

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 458686847 | 5 | 2 min | 79,105 | 2459229 to 2460286 |

## K2-117 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 87 | folded (SNR 10.9) | — | 0.03651 +0.00186 −0.00191 | 86.94 +1.15 −0.75 | 0.426 +0.103 −0.160 | 7.99 +0.16 −0.16 | 1.172 +0.061 −0.065 | 1333 +139 −136 | ok, 87 windows |

TESS: too shallow to time transit by transit; all 99 transits folded at one period: T0 2459756.98742 ± 0.00107, P 1.2916089 ± 0.00000453 d, 1380 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-117 b folded, TESS](figures/K2-117_b_tess_fold.svg)

## K2-117 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 6.51) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.51; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-117 b, K2-117 c subtracted; 78,842 points over 1056.49 d, white noise 5745 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.21765 d | 2358 | 0.95 | 5.95 | 10 | candidate |
| 1.576997 d | 938.3 | 0.72 | 5.346 | 68 | candidate |
| 2.408049 d | 1145 | 0.651 | 5.212 | 47 | candidate |
| 4.453285 d | 1138 | 1.29 | 5.104 | 24 | candidate |
| 2.836975 d | 1981 | 0.24 | 4.908 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

