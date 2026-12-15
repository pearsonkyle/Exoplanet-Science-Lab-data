# Kepler-1736

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003109930 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1736 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 34 | folded (SNR 17.8) | — | 0.01710 +0.00051 −0.00049 | 89.67 +0.23 −0.30 | 0.197 +0.166 −0.136 | 34.70 +0.97 −1.71 | 8.272 +0.145 −0.153 | 293 +18 −17 | ok, 34 windows |

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455709.75679 ± 0.00738, P 37.8100908 ± 0.000662 d, 278 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1736 b folded, Kepler](figures/Kepler-1736_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1736 b subtracted; 64,562 points over 1459.45 d, white noise 340.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.60759 d | 258.5 | 0.71 | 6.028 | 0 |  (0 transits with data) |
| 35.49747 d | 290.4 | 0.719 | 5.757 | 0 |  (0 transits with data) |
| 22.06319 d | 173.9 | 1.36 | 5.698 | 41 | candidate |
| 26.30384 d | 171.9 | 1.31 | 5.373 | 31 | alias |
| 16.74951 d | 186.3 | 0.7 | 5.268 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

