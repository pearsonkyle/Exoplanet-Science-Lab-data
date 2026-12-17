# Kepler-1889

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005980783 | 14 | 29 min | 54,969 | 2455185 to 2456424 |

## Kepler-1889 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 31 | folded (SNR 10.9) | — | 0.01809 +0.00097 −0.00097 | 89.20 +0.29 −0.20 | 0.525 +0.105 −0.167 | 37.94 +2.62 −2.33 | 6.571 +0.320 −0.387 | 327 +36 −34 | ok, 30 windows |

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455786.99846 ± 0.00552, P 37.3032231 ± 0.000576 d, 331 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1889 b folded, Kepler](figures/Kepler-1889_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1889 b subtracted; 54,770 points over 1238.54 d, white noise 500.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.52618 d | 204.6 | 0.316 | 6.158 | 0 |  (0 transits with data) |
| 13.67665 d | 240.7 | 1.01 | 5.673 | 8 | candidate |
| 27.20532 d | 311.1 | 1.17 | 5.665 | 16 | candidate |
| 6.459141 d | 205.8 | 0.677 | 5.646 | 0 |  (0 transits with data) |
| 25.26223 d | 361.5 | 0.869 | 5.603 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

