# Kepler-1901

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159647219 | 3 | 2 min | 56,021 | 2459391 to 2459824 |
| Kepler | kplr009020114 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1901 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 378 | folded (SNR 12) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 416 transits folded at one period: T0 2455695.73447 ± 0.00131, P 3.4841359 ± 0.0000108 d, 131 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1901 b subtracted; 55,856 points over 433.571 d, white noise 23930 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.91655 d | 19510 | 0.608 | 6.058 | 4 | candidate |
| 0.7019905 d | 4000 | 0.364 | 5.425 | 112 | alias |
| 0.5342243 d | 3296 | 0.386 | 5.36 | 146 | candidate |
| 0.8922613 d | 5624 | 0.214 | 5.147 | 87 | alias |
| 3.100091 d | 10150 | 0.214 | 5.052 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1901 b subtracted; 64,596 points over 1459.45 d, white noise 323.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.87605 d | 265.6 | 2.66 | 7.116 | 18 | threshold |
| 36.63872 d | 204.6 | 1.38 | 5.543 | 29 | candidate |
| 1.872935 d | 64.06 | 0.631 | 5.205 | 0 |  (0 transits with data) |
| 1.709889 d | 105.9 | 0.207 | 5.18 | 0 |  (0 transits with data) |
| 1.934281 d | 85.26 | 0.358 | 5.158 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

