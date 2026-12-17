# Kepler-1940

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008951205 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1940 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 267 | folded (SNR 15) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 293 transits folded at one period: T0 2455693.54671 ± 0.00168, P 4.9505716 ± 0.0000198 d, 230 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1940 b subtracted; 64,594 points over 1459.45 d, white noise 441.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.973779 d | 186.1 | 0.819 | 5.625 | 0 |  (0 transits with data) |
| 2.544877 d | 119 | 0.478 | 5.448 | 0 |  (0 transits with data) |
| 2.062212 d | 110.5 | 0.406 | 5.147 | 0 |  (0 transits with data) |
| 5.087002 d | 137.9 | 0.641 | 5.115 | 0 |  (0 transits with data) |
| 4.035214 d | 90.71 | 1.12 | 5.018 | 87 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

