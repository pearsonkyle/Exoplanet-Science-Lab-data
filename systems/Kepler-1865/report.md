# Kepler-1865

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006211812 | 16 | 29 min | 63,169 | 2455003 to 2456424 |

## Kepler-1865 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 523 | folded (SNR 16.8) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 556 transits folded at one period: T0 2455713.96864 ± 0.00101, P 2.5240217 ± 0.00000622 d, 238 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1865 b subtracted; 62,966 points over 1421.19 d, white noise 439 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.9956 d | 213 | 1.86 | 5.741 | 48 | candidate |
| 0.8307413 d | 104.7 | 0.194 | 5.243 | 0 |  (0 transits with data) |
| 1.627224 d | 97.44 | 0.418 | 5.117 | 0 |  (0 transits with data) |
| 0.7986285 d | 67.06 | 0.425 | 5.063 | 0 |  (0 transits with data) |
| 2.067158 d | 103.2 | 0.453 | 5.027 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

