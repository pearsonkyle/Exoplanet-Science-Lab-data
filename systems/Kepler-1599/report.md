# Kepler-1599

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005860968 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1599 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | not recovered (fold SNR 4.84) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.84; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1599 b subtracted; 49,994 points over 1426.41 d, white noise 313.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.93466 d | 146.8 | 1.05 | 4.865 | 8 | candidate |
| 25.07173 d | 255.2 | 0.55 | 4.827 | 0 |  (0 transits with data) |
| 61.12281 d | 380.5 | 0.74 | 4.817 | 0 |  (0 transits with data) |
| 64.96209 d | 159.9 | 3.94 | 4.758 | 15 | candidate |
| 14.4883 d | 162.5 | 0.703 | 4.561 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

