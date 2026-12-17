# Kepler-861

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009589323 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-861 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 341 | folded (SNR 41.3) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 365 transits folded at one period: T0 2455694.34131 ± 0.0014, P 3.9496189 ± 0.0000132 d, 668 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-861 b subtracted; 64,594 points over 1459.45 d, white noise 476.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.41258 d | 193.9 | 1.84 | 5.977 | 71 | candidate |
| 1.630322 d | 102.1 | 0.475 | 5.359 | 0 |  (0 transits with data) |
| 0.6326987 d | 71.72 | 0.36 | 5.245 | 0 |  (0 transits with data) |
| 1.578963 d | 59.55 | 1.28 | 5.2 | 489 | alias |
| 2.122473 d | 86.64 | 0.804 | 5.18 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

