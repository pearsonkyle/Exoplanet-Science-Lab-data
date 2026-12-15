# Kepler-183

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004270253 | 14 | 29 min, 59 s | 85,746 | 2454965 to 2456424 |

## Kepler-183 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 174 | folded (SNR 28.9) | — | 0.02164 +0.00064 −0.00068 | 86.46 +0.26 −0.25 | 0.793 +0.021 −0.027 | 12.82 +0.60 −0.49 | 2.183 +0.052 −0.039 | 468 +28 −29 | ok, 84 windows |

Kepler: too shallow to time transit by transit; all 193 transits folded at one period: T0 2455695.01861 ± 0.00183, P 5.6879994 ± 0.0000246 d, 413 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-183 b folded, Kepler](figures/Kepler-183_b_kepler_fold.svg)

## Kepler-183 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 88 | folded (SNR 30.1) | — | 0.02294 +0.00046 −0.00045 | 88.24 +0.19 −0.18 | 0.638 +0.039 −0.047 | 20.74 +0.93 −0.88 | 3.430 +0.053 −0.053 | 526 +22 −20 | ok, 85 windows |

Kepler: too shallow to time transit by transit; all 95 transits folded at one period: T0 2455698.42918 ± 0.00286, P 11.6370296 ± 0.0000789 d, 487 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-183 c folded, Kepler](figures/Kepler-183_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-183 b, Kepler-183 c subtracted; 85,395 points over 1459.46 d, white noise 343.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.348556 d | 116.2 | 0.456 | 5.987 | 10 | alias |
| 0.5315983 d | 55.34 | 0.428 | 5.798 | 50 | alias |
| 2.402061 d | 82.79 | 0.771 | 5.447 | 12 | alias |
| 1.1813 d | 77.04 | 0.426 | 5.397 | 23 | alias |
| 1.020835 d | 76.04 | 0.376 | 5.351 | 26 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

