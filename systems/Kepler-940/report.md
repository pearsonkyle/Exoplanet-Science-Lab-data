# Kepler-940

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010213902 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-940 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 23 | folded (SNR 21.9) | — | 0.02536 +0.00078 −0.00079 | 89.71 +0.17 −0.13 | 0.357 +0.128 −0.201 | 70.83 +3.54 −3.89 | 6.167 +0.191 −0.185 | 643 +40 −40 | ok, 23 windows |

Kepler: too shallow to time transit by transit; all 25 transits folded at one period: T0 2455686.60591 ± 0.00514, P 59.6219367 ± 0.000727 d, 657 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-940 b folded, Kepler](figures/Kepler-940_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-940 b subtracted; 64,565 points over 1459.45 d, white noise 444.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.75852 d | 222.3 | 1.17 | 5.722 | 14 | alias |
| 32.98806 d | 170.5 | 3.07 | 5.642 | 44 | candidate |
| 0.7780158 d | 60.2 | 0.592 | 5.469 | 0 |  (0 transits with data) |
| 10.03104 d | 147.1 | 1.22 | 5.4 | 63 | candidate |
| 7.530138 d | 94.73 | 2.3 | 5.354 | 171 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

