# Kepler-1354

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr002442448 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1354 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 18 | folded (SNR 16.4) | — | 0.01708 +0.00060 −0.00060 | 89.65 +0.18 −0.14 | 0.365 +0.123 −0.179 | 59.95 +2.90 −3.44 | 9.261 +0.180 −0.180 | 292 +21 −20 | ok, 17 windows |

Kepler: too shallow to time transit by transit; all 19 transits folded at one period: T0 2455676.32342 ± 0.00824, P 76.6135289 ± 0.0015 d, 274 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1354 b folded, Kepler](figures/Kepler-1354_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1354 b subtracted; 64,570 points over 1459.45 d, white noise 273 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.78875 d | 128.3 | 3.28 | 5.813 | 29 | candidate |
| 54.54537 d | 160 | 2.4 | 5.722 | 23 | candidate |
| 0.6044852 d | 64.08 | 0.159 | 5.608 | 0 |  (0 transits with data) |
| 27.28485 d | 111.4 | 2.34 | 5.429 | 46 | candidate |
| 24.46391 d | 121 | 1.55 | 5.4 | 57 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

