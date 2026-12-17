# Kepler-708

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006784235 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-708 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 430 | folded (SNR 59) | — | 0.02509 +0.00123 −0.00079 | 87.49 +1.67 −1.54 | 0.430 +0.179 −0.273 | 9.79 +0.92 −1.18 | 2.304 +0.053 −0.041 | 630 +63 −39 | ok, 181 windows |

Kepler: too shallow to time transit by transit; all 455 transits folded at one period: T0 2455695.74995 ± 0.0019, P 3.1678966 ± 0.0000143 d, 683 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-708 b folded, Kepler](figures/Kepler-708_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-708 b subtracted; 64,589 points over 1459.45 d, white noise 445.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.595447 d | 116.1 | 0.9 | 5.282 | 0 |  (0 transits with data) |
| 2.872976 d | 127.8 | 0.439 | 5.214 | 0 |  (0 transits with data) |
| 1.227427 d | 87.18 | 0.407 | 5.2 | 0 |  (0 transits with data) |
| 2.130392 d | 75.6 | 0.894 | 5.073 | 0 |  (0 transits with data) |
| 1.084428 d | 71.29 | 0.494 | 5.003 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

