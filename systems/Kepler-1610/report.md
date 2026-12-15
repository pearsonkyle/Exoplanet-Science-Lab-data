# Kepler-1610

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009100953 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1610 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 128 | folded (SNR 9.35) | — | 0.01538 +0.00078 −0.00078 | 89.60 +0.28 −0.37 | 0.161 +0.148 −0.113 | 23.21 +0.87 −0.82 | 2.847 +0.106 −0.111 | 236 +25 −23 | ok, 124 windows |

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455806.61984 ± 0.00328, P 8.7018331 ± 0.0000797 d, 229 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1610 b folded, Kepler](figures/Kepler-1610_b_kepler_fold.svg)

## Kepler-1610 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 27 | folded (SNR 9.95) | — | 0.02205 +0.00117 −0.00116 | 89.56 +0.09 −0.07 | 0.555 +0.072 −0.103 | 72.15 +3.31 −3.29 | 4.100 +0.176 −0.168 | 486 +53 −50 | ok, 26 windows |

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455793.29781 ± 0.00425, P 44.9854906 ± 0.000535 d, 459 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1610 c folded, Kepler](figures/Kepler-1610_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1610 b, Kepler-1610 c subtracted; 54,800 points over 1238.54 d, white noise 584.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.75123 d | 301.5 | 2.17 | 8.119 | 75 | threshold |
| 7.375619 d | 196.9 | 2.12 | 7.487 | 153 | alias (odd/even depths differ by 4.1σ; odd/even depths differ by 3.9σ (309 and 104 ppm): an eclipsing binary at 14.7512 d?) |
| 29.50236 d | 354.3 | 1.98 | 6.434 | 37 | alias |
| 44.25521 d | 376.2 | 2.69 | 6.274 | 23 | residue |
| 2.458523 d | 92.93 | 2.05 | 6.046 | 463 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

