# Kepler-389

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008753896 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## Kepler-389 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 351 | folded (SNR 16) | — | 0.01841 +0.00259 −0.00189 | 87.11 +1.47 −0.93 | 0.604 +0.188 −0.300 | 12.03 +0.61 −0.52 | 1.673 +0.293 −0.343 | 339 +102 −66 | ok, 85 windows |

Kepler: too shallow to time transit by transit; all 377 transits folded at one period: T0 2455806.18293 ± 0.00164, P 3.2441718 ± 0.0000148 d, 298 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-389 b folded, Kepler](figures/Kepler-389_b_kepler_fold.svg)

## Kepler-389 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 82 | folded (SNR 9.36) | — | 0.01717 +0.00114 −0.00102 | 89.36 +0.41 −0.38 | 0.367 +0.207 −0.235 | 32.61 +1.52 −1.42 | 3.194 +0.235 −0.356 | 295 +40 −34 | ok, 80 windows |

Kepler: too shallow to time transit by transit; all 85 transits folded at one period: T0 2455804.01434 ± 0.00301, P 14.5117969 ± 0.000122 d, 295 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-389 c folded, Kepler](figures/Kepler-389_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-389 b, Kepler-389 c subtracted; 54,792 points over 1238.54 d, white noise 553.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.128849 d | 230.3 | 1.27 | 6.835 | 88 | candidate |
| 21.38653 d | 382.4 | 1.29 | 6.694 | 33 | alias |
| 56.7007 d | 414.3 | 2.4 | 6.262 | 21 | candidate |
| 0.6951882 d | 102.2 | 0.381 | 5.331 | 0 |  (0 transits with data) |
| 0.9608993 d | 77.45 | 0.849 | 5.107 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

