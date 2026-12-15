# Kepler-1585

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008507475 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1585 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 313 | folded (SNR 13.1) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 341 transits folded at one period: T0 2455806.31376 ± 0.00136, P 3.5827579 ± 0.0000137 d, 280 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1585 b subtracted; 54,775 points over 1238.54 d, white noise 594.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.94135 d | 341.3 | 7.05 | 6.721 | 13 | candidate (inconsistent depths: χ²/dof 6.3) |
| 10.73317 d | 111.9 | 6.2 | 6.041 | 108 | candidate |
| 18.98551 d | 172.7 | 4.89 | 6.029 | 59 | candidate |
| 0.6298359 d | 145.3 | 0.211 | 5.862 | 0 |  (0 transits with data) |
| 3.007501 d | 177 | 0.608 | 5.518 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

