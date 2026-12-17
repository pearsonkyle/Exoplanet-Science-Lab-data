# Kepler-1909

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006945786 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1909 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 561 | folded (SNR 11.3) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 601 transits folded at one period: T0 2455693.13318 ± 0.00186, P 2.3916278 ± 0.0000106 d, 138 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1909 b subtracted; 64,585 points over 1459.45 d, white noise 518.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.050852 d | 174.7 | 0.943 | 6.06 | 0 |  (0 transits with data) |
| 58.66113 d | 397.4 | 1.51 | 5.721 | 23 | candidate |
| 1.56176 d | 206.4 | 0.142 | 5.425 | 0 |  (0 transits with data) |
| 1.630081 d | 94.12 | 0.662 | 5.361 | 0 |  (0 transits with data) |
| 1.53497 d | 113.3 | 0.412 | 5.201 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

