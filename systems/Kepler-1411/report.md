# Kepler-1411

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007347246 | 14 | 29 min | 54,964 | 2455185 to 2456424 |

## Kepler-1411 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 14 | folded (SNR 11.6) | — | 0.02549 +0.00109 −0.00114 | 89.51 +0.07 −0.07 | 0.698 +0.046 −0.062 | 81.55 +5.29 −4.97 | 6.067 +0.184 −0.166 | 650 +57 −57 | ok, 14 windows |

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455829.04058 ± 0.00538, P 86.1165719 ± 0.0013 d, 559 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1411 b folded, Kepler](figures/Kepler-1411_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1411 b subtracted; 54,788 points over 1238.54 d, white noise 551.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.08394 d | 399.6 | 2.06 | 6.034 | 22 | candidate |
| 76.80573 d | 413.2 | 2.62 | 5.711 | 14 | candidate |
| 2.946633 d | 166.3 | 0.563 | 5.657 | 0 |  (0 transits with data) |
| 52.56035 d | 320.9 | 2.3 | 5.384 | 22 | candidate |
| 61.52511 d | 306.1 | 2.87 | 5.319 | 19 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

