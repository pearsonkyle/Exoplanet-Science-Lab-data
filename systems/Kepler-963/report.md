# Kepler-963

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272605867 | 2 | 2 min | 35,262 | 2460507 to 2460559 |
| Kepler | kplr008832512 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-963 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 136 | folded (SNR 26.1) | — | 0.02510 +0.00068 −0.00065 | 89.20 +0.44 −0.36 | 0.311 +0.124 −0.167 | 22.41 +0.85 −1.00 | 3.316 +0.065 −0.061 | 630 +35 −32 | ok, 133 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 146 transits folded at one period: T0 2455693.07879 ± 0.00248, P 9.9769063 ± 0.0000588 d, 661 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-963 b folded, Kepler](figures/Kepler-963_b_kepler_fold.svg)

## Kepler-963 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | not recovered (fold SNR 2.14) | — | — | — | — | — | — | — | not run |
| Kepler | 1452 | not recovered (fold SNR 6.06) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.06; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-963 b, Kepler-963 c subtracted; 35,099 points over 52.6541 d, white noise 23360 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.768321 d | 7347 | 0.419 | 5.439 | 28 | candidate |
| 5.840736 d | 7563 | 1.25 | 5.232 | 8 | candidate |
| 2.922446 d | 4692 | 1.55 | 5.187 | 16 | candidate |
| 1.949844 d | 5464 | 0.739 | 5.097 | 25 | candidate |
| 18.09533 d | 5995 | 4.66 | 4.887 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-963 b, Kepler-963 c subtracted; 64,537 points over 1459.45 d, white noise 312 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.018107 d | 95.04 | 8.91 | 17.11 | 1329 | threshold (inconsistent depths: χ²/dof 1.8) |
| 0.8387195 d | 83.06 | 8.38 | 15.95 | 1604 | threshold (inconsistent depths: χ²/dof 1.3) |
| 2.036101 d | 103.8 | 8.74 | 13.08 | 667 | alias (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.507, 84% of the transit's depth (SNR 11.0): a companion that bright is a star (eclipsing binary)) |
| 1.677415 d | 88.37 | 8.87 | 12.34 | 805 | alias (inconsistent depths: χ²/dof 1.5; secondary eclipse at phase 0.478, 77% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 0.7705289 d | 63.29 | 6.37 | 11.47 | 1747 | threshold (inconsistent depths: χ²/dof 1.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

