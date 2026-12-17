# Kepler-707

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159217349 | 3 | 2 min | 50,406 | 2460480 to 2460559 |
| Kepler | kplr006685526 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-707 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 596 | folded (SNR 30.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 642 transits folded at one period: T0 2455695.20426 ± 0.00166, P 2.2374919 ± 0.00000883 d, 248 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-707 b subtracted; 50,125 points over 79.3179 d, white noise 26290 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9926941 d | 2662 | 1.28 | 5.277 | 72 | candidate |
| 1.693149 d | 9207 | 0.2 | 5.167 | 40 | alias |
| 1.93268 d | 3833 | 1.22 | 5.103 | 35 | candidate |
| 4.468353 d | 6013 | 1.05 | 4.979 | 16 | alias |
| 7.260098 d | 7165 | 1.22 | 4.966 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-707 b subtracted; 64,605 points over 1459.45 d, white noise 329.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.50559 d | 292 | 2.81 | 6.471 | 13 | candidate |
| 89.01552 d | 311.1 | 2.21 | 6.41 | 14 | candidate (one transit deviates (epoch 14, 4.0σ; another planet's transit or a gap's edge?)) |
| 2.670435 d | 102.4 | 0.515 | 5.875 | 0 |  (0 transits with data) |
| 0.9566909 d | 41.04 | 0.869 | 5.137 | 0 |  (0 transits with data) |
| 1.913371 d | 94.12 | 0.329 | 5.105 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

