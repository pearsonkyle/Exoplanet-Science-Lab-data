# Kepler-832

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009034103 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-832 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 185 | folded (SNR 21.4) | — | 0.01942 +0.00050 −0.00051 | 89.38 +0.45 −0.64 | 0.153 +0.147 −0.110 | 13.96 +0.43 −0.46 | 3.913 +0.103 −0.097 | 377 +20 −20 | ok, 184 windows |

Kepler: too shallow to time transit by transit; all 203 transits folded at one period: T0 2455691.29468 ± 0.00332, P 7.1396729 ± 0.0000562 d, 380 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** velocity search incomplete.

![Kepler-832 b folded, Kepler](figures/Kepler-832_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-832 b subtracted; 64,573 points over 1459.45 d, white noise 581 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.807673 d | 228.7 | 0.728 | 5.862 | 0 |  (0 transits with data) |
| 5.432441 d | 159.2 | 1.07 | 5.498 | 44 | candidate |
| 2.001963 d | 145.9 | 0.45 | 5.397 | 0 |  (0 transits with data) |
| 0.9092669 d | 132.2 | 0.264 | 5.353 | 0 |  (0 transits with data) |
| 0.7690694 d | 98.68 | 0.361 | 5.283 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

