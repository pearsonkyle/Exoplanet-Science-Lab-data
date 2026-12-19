# TOI-1744

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229455001 | 38 | 2 min | 600,861 | 2458683 to 2460663 |

## TOI-1744.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | folded (SNR 29.6) | — | 0.02347 +0.00078 −0.00068 | 88.24 +0.12 −0.12 | 0.894 +0.012 −0.013 | 29.05 +1.65 −1.48 | 2.930 +0.056 −0.057 | 551 +37 −31 | ok, 34 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2459662.62567 ± 0.00248, P 22.3416825 ± 0.0000968 d, 413 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 300.6 m/s, mass < 4.638 M Jup (95%), e held.

![TOI-1744.01 folded, TESS](figures/TOI-1744.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1744.01 subtracted; 598,051 points over 1979.43 d, white noise 621.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.958466 d | 23.15 | 1.15 | 5.261 | 875 | candidate |
| 13.30413 d | 58.12 | 2.63 | 5.214 | 58 | candidate |
| 1.645729 d | 25.99 | 1.26 | 4.754 | 516 | alias |
| 0.5479895 d | 25.1 | 0.449 | 4.738 | 1531 | candidate |
| 3.291127 d | 51.12 | 0.62 | 4.64 | 256 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

