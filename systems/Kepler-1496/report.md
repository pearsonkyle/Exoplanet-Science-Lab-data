# Kepler-1496

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009027909 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1496 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 22 | folded (SNR 8.45) | — | 0.01289 +0.00070 −0.00072 | 89.44 +0.16 −0.13 | 0.546 +0.089 −0.132 | 56.19 +3.71 −3.72 | 7.546 +0.283 −0.351 | 166 +19 −18 | ok, 22 windows |

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455714.43109 ± 0.00908, P 64.6579942 ± 0.00139 d, 138 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1496 b folded, Kepler](figures/Kepler-1496_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1496 b subtracted; 64,548 points over 1459.45 d, white noise 257.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.29933 d | 173.6 | 1.43 | 5.855 | 29 | candidate |
| 13.02678 d | 105.7 | 1.18 | 5.483 | 18 | alias |
| 14.58032 d | 104.4 | 1.23 | 5.428 | 44 | candidate |
| 5.736259 d | 53.07 | 1.68 | 5.128 | 229 | candidate |
| 25.42171 d | 92.55 | 2.35 | 5.068 | 55 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

