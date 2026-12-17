# Kepler-445

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268060194 | 3 | 2 min | 55,100 | 2459420 to 2459824 |
| Kepler | kplr009730163 | 8 | 29 min, 59 s | 62,802 | 2455372 to 2456424 |

## Kepler-445 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | folded (SNR 21.5) | — | 0.05001 +0.00468 −0.00463 | 89.29 +0.49 −0.73 | 0.262 +0.252 −0.178 | 20.64 +2.86 −2.24 | 1.092 +0.133 −0.145 | 2501 +490 −442 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 189 transits folded at one period: T0 2455897.17905 ± 0.00101, P 2.9841759 ± 0.00000992 d, 2260 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-445 b folded, Kepler](figures/Kepler-445_b_kepler_fold.svg)

## Kepler-445 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 44.9) | — | 0.07334 +0.00350 −0.00357 | 89.54 +0.33 −0.49 | 0.214 +0.198 −0.155 | 26.06 +1.60 −2.10 | 1.489 +0.085 −0.075 | 5378 +526 −511 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 118 transits folded at one period: T0 2455897.04693 ± 0.0012, P 4.8712256 ± 0.0000193 d, 5610 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-445 c folded, Kepler](figures/Kepler-445_c_kepler_fold.svg)

## Kepler-445 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | folded (SNR 9.49) | — | 0.07053 +0.05588 −0.03595 | 87.35 +1.66 −1.68 | 2.030 +1.420 −1.257 | 45.37 +8.50 −6.40 | 0.000 +0.953 −0.000 | 4975 +11005 −3779 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 73 transits folded at one period: T0 2455896.60885 ± 0.00173, P 8.1527426 ± 0.0000466 d, 1450 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-445 d folded, Kepler](figures/Kepler-445_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-445 b, Kepler-445 c, Kepler-445 d subtracted; 54,948 points over 404.233 d, white noise 72180 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.131126 d | 14760 | 1.26 | 5.953 | 35 | candidate |
| 2.062543 d | 46040 | 0.0972 | 5.448 | 33 | alias |
| 0.7053863 d | 10690 | 0.64 | 5.402 | 110 | candidate |
| 3.153788 d | 20740 | 0.779 | 5.351 | 23 | unstable |
| 6.435106 d | 37570 | 0.455 | 5.294 | 12 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-445 b, Kepler-445 c, Kepler-445 d subtracted; 62,569 points over 1051.5 d, white noise 1976 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.96181 d | 3425 | 0.763 | 6.839 | 1 |  (1 transit with data) |
| 50.29916 d | 3389 | 0.736 | 6.062 | 0 |  (0 transits with data) |
| 89.28626 d | 3960 | 0.755 | 5.945 | 1 |  (1 transit with data) |
| 71.93908 d | 4308 | 0.763 | 5.936 | 0 |  (0 transits with data) |
| 86.29801 d | 3850 | 0.811 | 5.758 | 1 |  (1 transit with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

