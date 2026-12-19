# TOI-1777

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 29191624 | 2 | 2 min | 33,807 | 2458870 to 2459636 |

## TOI-1777.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 10.3) | — | 0.02159 +0.00108 −0.00101 | 88.17 +0.15 −0.15 | 0.817 +0.025 −0.033 | 25.48 +1.35 −1.30 | 2.701 +0.115 −0.106 | 466 +48 −43 | ok, 4 windows |

TESS: too shallow to time transit by transit; all 6 transits folded at one period: T0 2459254.20379 ± 0.00267, P 14.6500790 ± 0.000177 d, 382 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 160.7 m/s, mass < 2.022 M Jup (95%), e held.

![TOI-1777.01 folded, TESS](figures/TOI-1777.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1777.01 subtracted; 33,696 points over 765.512 d, white noise 539 ppm; periods 0.5 to 36.8 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.41007 d | 230.1 | 2 | 7.166 | 7 | candidate |
| 5.698002 d | 250.9 | 0.873 | 6.075 | 9 | candidate |
| 2.24737 d | 168.2 | 0.8 | 5.905 | 21 | candidate |
| 2.138007 d | 141.4 | 1.04 | 5.81 | 22 | candidate |
| 12.81992 d | 221.4 | 2.26 | 5.584 | 4 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

