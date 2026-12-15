# Kepler-1859

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009896018 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1859 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 492 | folded (SNR 15.6) | — | 0.01077 +0.00037 −0.00038 | 88.77 +0.84 −1.14 | 0.160 +0.142 −0.109 | 7.45 +0.26 −0.25 | 2.779 +0.087 −0.084 | 116 +8 −8 | ok, 465 windows |

Kepler: too shallow to time transit by transit; all 529 transits folded at one period: T0 2455695.08900 ± 0.00242, P 2.7295970 ± 0.0000157 d, 114 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1859 b folded, Kepler](figures/Kepler-1859_b_kepler_fold.svg)

## Kepler-1859 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 372 | folded (SNR 13.4) | — | 0.01062 +0.00056 −0.00049 | 87.55 +1.33 −1.04 | 0.408 +0.145 −0.217 | 9.39 +0.52 −0.48 | 2.707 +0.158 −0.197 | 113 +12 −10 | ok, 350 windows |

Kepler: too shallow to time transit by transit; all 401 transits folded at one period: T0 2455695.85170 ± 0.00218, P 3.5964695 ± 0.0000186 d, 119 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1859 c folded, Kepler](figures/Kepler-1859_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1859 b, Kepler-1859 c subtracted; 64,583 points over 1459.45 d, white noise 341.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.30154 d | 128.7 | 4.05 | 10.67 | 126 | threshold |
| 30.90453 d | 177.5 | 3.72 | 8.451 | 45 | alias |
| 20.60335 d | 141.5 | 3.84 | 8.351 | 67 | alias |
| 5.552972 d | 75.42 | 3.04 | 7.473 | 238 | threshold |
| 3.433618 d | 74.94 | 1.79 | 7.288 | 379 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

