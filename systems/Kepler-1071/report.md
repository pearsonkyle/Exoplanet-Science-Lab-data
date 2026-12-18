# Kepler-1071

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008956206 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1071 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 218 | folded (SNR 29.3) | — | 0.02798 +0.00187 −0.00124 | 87.17 +0.32 −0.36 | 0.769 +0.088 −0.052 | 15.72 +0.87 −0.77 | 2.075 +0.079 −0.347 | 783 +108 −68 | ok, 57 windows |

Kepler: too shallow to time transit by transit; all 234 transits folded at one period: T0 2455694.95936 ± 0.00172, P 6.1799949 ± 0.0000252 d, 598 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1071 b folded, Kepler](figures/Kepler-1071_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1071 b subtracted; 64,533 points over 1459.45 d, white noise 531.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.67335 d | 1608 | 0.878 | 12.08 | 0 | threshold (0 transits with data) |
| 49.83664 d | 760.6 | 0.874 | 8.349 | 0 | alias (0 transits with data) |
| 33.22522 d | 378.5 | 1.94 | 7.621 | 39 | alias (inconsistent depths: χ²/dof 3.0) |
| 67.97628 d | 263.4 | 6.31 | 7.133 | 20 | residue (inconsistent depths: χ²/dof 3.2) |
| 22.64526 d | 334.7 | 1.29 | 6.9 | 44 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

