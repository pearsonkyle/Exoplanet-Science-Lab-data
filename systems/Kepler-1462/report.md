# Kepler-1462

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006880517 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-1462 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 17 | folded (SNR 13.1) | — | 0.02450 +0.00094 −0.00098 | 89.92 +0.06 −0.08 | 0.113 +0.110 −0.079 | 80.39 +2.71 −3.48 | 6.315 +0.288 −0.190 | 600 +47 −47 | ok, 17 windows |

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455795.58193 ± 0.00628, P 65.6489210 ± 0.00115 d, 565 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1462 b folded, Kepler](figures/Kepler-1462_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1462 b subtracted; 54,778 points over 1238.54 d, white noise 603.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.27089 d | 276.3 | 1.24 | 5.807 | 46 | candidate |
| 16.85231 d | 289 | 1.37 | 5.615 | 55 | candidate |
| 19.88776 d | 323.3 | 1.23 | 5.574 | 27 | candidate |
| 59.21742 d | 277.5 | 4.72 | 5.462 | 20 | alias |
| 24.52634 d | 325.1 | 1.44 | 5.241 | 44 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

