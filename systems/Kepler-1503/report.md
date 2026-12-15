# Kepler-1503

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007288306 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1503 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 15 | folded (SNR 9.79) | — | 0.02338 +0.00141 −0.00145 | 89.41 +0.07 −0.06 | 0.763 +0.048 −0.063 | 74.64 +3.82 −4.29 | 6.773 +0.444 −0.460 | 547 +68 −66 | ok, 15 windows |

Kepler: too shallow to time transit by transit; all 15 transits folded at one period: T0 2455676.44882 ± 0.00636, P 96.1679287 ± 0.00145 d, 459 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1503 b folded, Kepler](figures/Kepler-1503_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1503 b subtracted; 64,600 points over 1459.45 d, white noise 561.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.31288 d | 465.2 | 1.33 | 5.907 | 18 | candidate |
| 27.91193 d | 240 | 2.22 | 5.736 | 50 | candidate |
| 42.51736 d | 369.8 | 1.51 | 5.701 | 29 | candidate |
| 16.48165 d | 229.3 | 1.35 | 5.499 | 58 | candidate |
| 4.083108 d | 192.2 | 0.459 | 5.427 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

