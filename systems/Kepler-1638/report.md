# Kepler-1638

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011037818 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1638 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1638 b subtracted; 64,494 points over 1459.45 d, white noise 287.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.86679 d | 186.2 | 1.69 | 5.523 | 28 | candidate |
| 1.452733 d | 61.52 | 0.453 | 5.416 | 0 |  (0 transits with data) |
| 5.230564 d | 88.04 | 0.756 | 5.346 | 0 |  (0 transits with data) |
| 18.62754 d | 109.8 | 1.82 | 5.314 | 69 | candidate |
| 10.46129 d | 106.4 | 1.04 | 5.297 | 15 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

