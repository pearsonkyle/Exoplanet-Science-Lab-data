# Kepler-1295

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009153570 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1295 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 346 | folded (SNR 11.4) | — | 0.01650 +0.00369 −0.00372 | 87.07 +1.73 −0.97 | 0.646 +0.190 −0.385 | 12.52 +0.73 −0.63 | 1.824 +0.429 −0.459 | 272 +135 −109 | ok, 29 windows |

Kepler: too shallow to time transit by transit; all 379 transits folded at one period: T0 2455693.99169 ± 0.00183, P 3.8136985 ± 0.0000166 d, 223 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1295 b folded, Kepler](figures/Kepler-1295_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1295 b subtracted; 64,589 points over 1459.45 d, white noise 625.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.22248 d | 136.5 | 3.79 | 6.3 | 148 | candidate (one transit deviates (epoch 68, 6.7σ; another planet's transit or a gap's edge?)) |
| 4.282495 d | 96.05 | 2.93 | 5.626 | 315 | candidate (inconsistent depths: χ²/dof 1.4) |
| 3.6049 d | 113.5 | 1.71 | 5.426 | 370 | alias (inconsistent depths: χ²/dof 1.6) |
| 1.342049 d | 90.29 | 0.962 | 5.258 | 0 |  (0 transits with data) |
| 2.277921 d | 70.09 | 2.38 | 5.002 | 592 | candidate (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

