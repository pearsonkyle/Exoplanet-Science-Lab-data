# Kepler-1427

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008895758 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1427 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1168 | folded (SNR 11.7) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 1255 transits folded at one period: T0 2455804.55934 ± 0.00133, P 0.9689732 ± 0.00000362 d, 99.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1427 b subtracted; 54,807 points over 1238.54 d, white noise 457.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.88433 d | 427.7 | 2.35 | 6.359 | 12 | candidate |
| 3.548953 d | 94.02 | 1.31 | 5.424 | 212 | candidate |
| 2.408158 d | 73.04 | 1.33 | 5.155 | 332 | candidate |
| 5.723691 d | 101.2 | 1.64 | 5.127 | 193 | candidate |
| 1.119521 d | 81.66 | 0.477 | 5.05 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

