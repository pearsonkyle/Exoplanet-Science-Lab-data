# Kepler-689

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004476123 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-689 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 49 | folded (SNR 22.5) | — | 0.02630 +0.00073 −0.00067 | 89.63 +0.24 −0.28 | 0.217 +0.146 −0.141 | 33.62 +1.24 −1.29 | 5.041 +0.160 −0.121 | 692 +39 −35 | ok, 49 windows |

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455701.81630 ± 0.00435, P 22.3664936 ± 0.000231 d, 689 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-689 b folded, Kepler](figures/Kepler-689_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-689 b subtracted; 51,651 points over 1459.45 d, white noise 610.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.05535 d | 315.5 | 0.758 | 5.787 | 0 |  (0 transits with data) |
| 2.272379 d | 188.6 | 0.426 | 5.599 | 0 |  (0 transits with data) |
| 15.82862 d | 265.9 | 1.38 | 5.449 | 57 | candidate |
| 5.276258 d | 112.9 | 2.45 | 5.329 | 205 | candidate |
| 10.5525 d | 152 | 2.62 | 5.306 | 104 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

