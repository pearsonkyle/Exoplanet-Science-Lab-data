# Kepler-1356

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007605093 | 8 | 29 min | 31,350 | 2455003 to 2456391 |

## Kepler-1356 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1001 | folded (SNR 18.2) | — | 0.01713 +0.00087 −0.00081 | 80.69 +1.61 −1.39 | 0.651 +0.070 −0.099 | 4.01 +0.19 −0.19 | 0.964 +0.065 −0.058 | 293 +31 −27 | ok, 872 windows |

Kepler: too shallow to time transit by transit; all 1102 transits folded at one period: T0 2455697.16858 ± 0.000781, P 0.6340028 ± 0.00000124 d, 256 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1356 b folded, Kepler](figures/Kepler-1356_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1356 b subtracted; 31,257 points over 1388.15 d, white noise 518.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.85811 d | 481.2 | 1.5 | 5.744 | 16 | alias |
| 32.48288 d | 432.3 | 1.12 | 4.679 | 5 | candidate |
| 28.40735 d | 377.6 | 1.15 | 4.635 | 7 | candidate |
| 5.281298 d | 213.1 | 0.608 | 4.486 | 0 |  (0 transits with data) |
| 25.3824 d | 405 | 0.778 | 4.319 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

