# Kepler-1609

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004556468 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1609 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | not recovered (fold SNR 5.15) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.15; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1609 b subtracted; 64,579 points over 1459.45 d, white noise 315.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.10385 d | 184 | 3.83 | 5.826 | 16 | candidate |
| 24.73963 d | 191.4 | 1.03 | 5.765 | 4 | candidate |
| 3.681647 d | 98.13 | 0.546 | 5.519 | 0 |  (0 transits with data) |
| 7.363353 d | 97.64 | 1.06 | 5.38 | 27 | alias |
| 20.65264 d | 126.4 | 1.77 | 5.345 | 62 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

