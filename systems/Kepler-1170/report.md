# Kepler-1170

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007960980 | 8 | 29 min | 31,350 | 2455003 to 2456391 |

## Kepler-1170 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 62 | folded (SNR 20.1) | — | 0.02764 +0.00080 −0.00077 | 89.60 +0.28 −0.38 | 0.157 +0.138 −0.110 | 22.35 +0.89 −0.85 | 3.432 +0.131 −0.109 | 764 +45 −42 | ok, 59 windows |

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455696.01101 ± 0.00296, P 9.9896818 ± 0.0000739 d, 758 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1170 b folded, Kepler](figures/Kepler-1170_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1170 b subtracted; 31,263 points over 1388.15 d, white noise 696.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.05041 d | 1001 | 0.682 | 5.896 | 0 |  (0 transits with data) |
| 88.7986 d | 595.5 | 3.1 | 5.598 | 8 | alias |
| 23.32191 d | 535.7 | 1.15 | 5.414 | 8 | candidate |
| 22.995 d | 294.5 | 3.32 | 5.17 | 28 | candidate |
| 18.87483 d | 515.4 | 0.846 | 5.149 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

