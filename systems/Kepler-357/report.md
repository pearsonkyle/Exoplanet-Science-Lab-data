# Kepler-357

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159649595 | 1 | 2 min | 16,950 | 2460507 to 2460533 |
| Kepler | kplr008164257 | 18 | 29 min, 59 s | 163,738 | 2454965 to 2456424 |

## Kepler-357 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 193 | folded (SNR 24.7) | — | 0.02047 +0.00057 −0.00052 | 89.46 +0.37 −0.44 | 0.172 +0.142 −0.116 | 18.16 +0.53 −0.47 | 2.724 +0.064 −0.087 | 419 +24 −21 | ok, 185 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 209 transits folded at one period: T0 2455695.82803 ± 0.0023, P 6.4753834 ± 0.0000354 d, 436 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-357 b folded, Kepler](figures/Kepler-357_b_kepler_fold.svg)

## Kepler-357 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.82) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 19) | — | 0.02827 +0.00248 −0.00290 | 88.57 +0.10 −0.09 | 0.875 +0.030 −0.040 | 34.95 +1.40 −1.34 | 1.999 +0.195 −0.183 | 799 +146 −156 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 81 transits folded at one period: T0 2455700.24828 ± 0.00179, P 16.8582874 ± 0.0000718 d, 605 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-357 c folded, Kepler](figures/Kepler-357_c_kepler_fold.svg)

## Kepler-357 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.44) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | folded (SNR 18.5) | — | 0.02433 +0.00076 −0.00067 | 89.87 +0.09 −0.11 | 0.159 +0.134 −0.105 | 70.07 +1.88 −1.80 | 5.417 +0.148 −0.129 | 592 +38 −32 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 29 transits folded at one period: T0 2455714.54957 ± 0.00469, P 49.5004607 ± 0.000551 d, 616 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-357 d folded, Kepler](figures/Kepler-357_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-357 b, Kepler-357 c, Kepler-357 d subtracted; 16,859 points over 26.582 d, white noise 30800 ppm; periods 0.5 to 13.291 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6115401 d | 23390 | 0.086 | 6.553 | 20 | candidate |
| 1.733388 d | 10750 | 0.712 | 5.355 | 14 | candidate |
| 5.997588 d | 19490 | 0.747 | 5.31 | 4 | alias |
| 2.715646 d | 19580 | 0.313 | 5.201 | 9 | candidate |
| 1.313382 d | 7494 | 1.07 | 5.197 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-357 b, Kepler-357 c, Kepler-357 d subtracted; 163,245 points over 1459.45 d, white noise 490.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.94861 d | 158.9 | 2.98 | 6.04 | 78 | unstable |
| 1.438175 d | 101 | 0.547 | 5.526 | 51 | alias |
| 6.140143 d | 159.8 | 0.815 | 5.225 | 13 | alias |
| 4.997298 d | 129.5 | 1.01 | 5.189 | 29 | alias |
| 2.038494 d | 119.3 | 0.484 | 5.167 | 37 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

