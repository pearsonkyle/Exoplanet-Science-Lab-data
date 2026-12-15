# Kepler-1669

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169457234 | 1 | 2 min | 17,852 | 2460340 to 2460367 |
| Kepler | kplr004770365 | 15 | 29 min | 59,039 | 2455003 to 2456424 |

## Kepler-1669 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 129 | folded (SNR 27.6) | — | 0.03060 +0.00090 −0.00092 | 88.96 +0.46 −0.32 | 0.430 +0.104 −0.172 | 23.75 +1.49 −1.40 | 2.858 +0.063 −0.045 | 936 +56 −56 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 139 transits folded at one period: T0 2455712.86937 ± 0.00236, P 9.5122003 ± 0.0000547 d, 948 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1669 b folded, Kepler](figures/Kepler-1669_b_kepler_fold.svg)

## Kepler-1669 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 753 | folded (SNR 31.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 813 transits folded at one period: T0 2455713.60590 ± 0.00133, P 1.6093263 ± 0.0000052 d, 590 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-1669 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 256 | folded (SNR 12) | — | 0.01695 +0.00105 −0.00111 | 88.73 +0.78 −0.74 | 0.325 +0.173 −0.198 | 14.50 +0.81 −0.74 | 2.365 +0.159 −0.148 | 287 +37 −36 | ok, 132 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 281 transits folded at one period: T0 2455713.18577 ± 0.00189, P 4.7293827 ± 0.0000323 d, 314 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1669 d folded, Kepler](figures/Kepler-1669_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1669 b, Kepler-1669 c, Kepler-1669 d subtracted; 17,751 points over 27.6585 d, white noise 62780 ppm; periods 0.5 to 13.829 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.956983 d | 39760 | 0.693 | 4.996 | 4 | candidate |
| 0.5658713 d | 13680 | 0.486 | 4.838 | 45 | candidate |
| 1.45152 d | 27350 | 0.319 | 4.824 | 17 | candidate |
| 0.5318601 d | 21050 | 0.186 | 4.706 | 47 | alias |
| 0.6907215 d | 27280 | 0.139 | 4.62 | 36 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1669 b, Kepler-1669 c, Kepler-1669 d subtracted; 58,851 points over 1421.19 d, white noise 764.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.16014 d | 756.8 | 2.06 | 6.425 | 14 | candidate |
| 22.13327 d | 294.4 | 3.02 | 5.867 | 51 | candidate |
| 1.105737 d | 142.7 | 0.385 | 4.499 | 0 |  (0 transits with data) |
| 0.7281509 d | 75.01 | 0.829 | 4.266 | 0 |  (0 transits with data) |
| 1.130391 d | 74.05 | 1.21 | 4.099 | 473 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

