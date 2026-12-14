# Kepler-1399

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009468551 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1399 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 699 | folded (SNR 13) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 744 transits folded at one period: T0 2455804.27994 ± 0.00173, P 1.6386478 ± 0.00000793 d, 124 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1399 b subtracted; 54,796 points over 1238.54 d, white noise 465.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.856961 d | 84.63 | 0.845 | 5.405 | 0 |  (0 transits with data) |
| 5.72309 d | 138.5 | 0.932 | 5.358 | 0 |  (0 transits with data) |
| 1.371353 d | 94.92 | 0.444 | 5.095 | 0 |  (0 transits with data) |
| 1.329913 d | 90.98 | 0.448 | 4.967 | 0 |  (0 transits with data) |
| 5.258931 d | 90.71 | 1.66 | 4.797 | 209 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

