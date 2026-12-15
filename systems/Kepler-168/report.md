# Kepler-168

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004757437 | 14 | 29 min | 51,814 | 2454965 to 2456424 |

## Kepler-168 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 241 | folded (SNR 18) | — | 0.01215 +0.00037 −0.00041 | 88.39 +1.00 −1.17 | 0.260 +0.172 −0.160 | 9.26 +0.37 −0.47 | 3.551 +0.108 −0.124 | 148 +9 −10 | ok, 236 windows |

Kepler: too shallow to time transit by transit; all 264 transits folded at one period: T0 2455693.31925 ± 0.00297, P 4.4253462 ± 0.0000312 d, 140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-168 b folded, Kepler](figures/Kepler-168_b_kepler_fold.svg)

## Kepler-168 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 84 | folded (SNR 40.6) | — | 0.02111 +0.00049 −0.00044 | 89.08 +0.54 −0.45 | 0.314 +0.129 −0.180 | 19.49 +0.73 −1.15 | 5.040 +0.065 −0.073 | 446 +21 −18 | ok, 83 windows |

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455694.65750 ± 0.00428, P 13.1932293 ± 0.000134 d, 448 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-168 c folded, Kepler](figures/Kepler-168_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-168 b, Kepler-168 c subtracted; 51,648 points over 1459.45 d, white noise 279.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.50791 d | 279.2 | 2.16 | 6.408 | 12 | candidate |
| 10.69605 d | 114 | 1.26 | 5.732 | 54 | candidate |
| 10.21608 d | 108.2 | 1.25 | 5.669 | 52 | candidate |
| 5.348145 d | 64.42 | 1.7 | 5.37 | 198 | alias |
| 2.403796 d | 79.02 | 0.455 | 5.093 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

