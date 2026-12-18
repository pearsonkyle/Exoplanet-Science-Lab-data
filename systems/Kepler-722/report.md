# Kepler-722

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008490993 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-722 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 329 | folded (SNR 33.3) | — | 0.02154 +0.00064 −0.00071 | 87.42 +0.72 −0.55 | 0.528 +0.082 −0.126 | 11.76 +0.79 −0.68 | 2.325 +0.082 −0.065 | 464 +28 −30 | ok, 326 windows |

Kepler: too shallow to time transit by transit; all 352 transits folded at one period: T0 2455695.82376 ± 0.00198, P 4.0935787 ± 0.0000193 d, 447 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.878 +0.375 −0.293 g/cm³, every a/R★ from it): Rp/R★ 0.02154 +0.00057 −0.00064, i 87.47 +0.74 −0.52°, b 0.523 +0.076 −0.128, a/R★ 11.85 +0.74 −0.65.

**Velocities:** no velocities.

![Kepler-722 b folded, Kepler](figures/Kepler-722_b_kepler_fold.svg)

## Kepler-722 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | folded (SNR 10.7) | — | 0.02199 +0.00128 −0.00123 | 89.63 +0.07 −0.06 | 0.665 +0.073 −0.099 | 102.19 +6.16 −5.41 | 6.125 +0.389 −0.469 | 483 +58 −53 | ok, 13 windows |

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455642.23879 ± 0.00509, P 105.1466654 ± 0.00127 d, 471 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.878 +0.375 −0.293 g/cm³, every a/R★ from it): Rp/R★ 0.02191 +0.00125 −0.00130, i 89.63 +0.06 −0.06°, b 0.661 +0.063 −0.085, a/R★ 103.16 +6.45 −5.68.

**Velocities:** no velocities.

![Kepler-722 c folded, Kepler](figures/Kepler-722_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-722 b, Kepler-722 c subtracted; 64,585 points over 1459.45 d, white noise 460.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.228306 d | 116.4 | 1.83 | 5.907 | 183 | candidate |
| 9.285536 d | 187.3 | 0.896 | 5.862 | 0 |  (0 transits with data) |
| 1.436761 d | 75.91 | 0.715 | 5.386 | 0 |  (0 transits with data) |
| 2.33681 d | 74.33 | 0.988 | 4.891 | 13 | candidate |
| 1.727866 d | 49.17 | 1.65 | 4.839 | 754 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

