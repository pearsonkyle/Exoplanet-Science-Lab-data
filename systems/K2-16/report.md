# K2-16

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281886199 | 3 | 2 min | 47,659 | 2459527 to 2460286 |
| K2 | ktwo201754305 | 1 | 29 min | 3,392 | 2456810 to 2456890 |

## EPIC 201754305 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| K2 | 27 | not recovered (fold SNR 5.51) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.51; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-16 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| K2 | 9 | folded (SNR 8.98) | — | 0.02735 +0.00210 −0.00203 | 89.29 +0.47 −0.42 | 0.329 +0.187 −0.218 | 26.18 +0.98 −0.86 | 2.151 +0.119 −0.172 | 748 +120 −107 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 11 transits folded at one period: T0 2456849.78639 ± 0.00294, P 7.6211700 ± 0.00097 d, 700 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-16 b folded, K2](figures/K2-16_b_k2_fold.svg)

## K2-16 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.82) | — | — | — | — | — | — | — | not run |
| K2 | 4 | folded (SNR 15.1) | — | 0.03589 +0.00179 −0.00181 | 89.84 +0.12 −0.17 | 0.132 +0.142 −0.096 | 46.45 +1.79 −1.48 | 3.192 +0.114 −0.144 | 1288 +132 −127 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.82; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 4 transits folded at one period: T0 2456847.70936 ± 0.00361, P 19.0438254 ± 0.00298 d, 1690 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-16 c folded, K2](figures/K2-16_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201754305 d, K2-16 b, K2-16 c subtracted; 47,470 points over 758.983 d, white noise 12850 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.756184 d | 5142 | 0.29 | 6.624 | 37 | candidate |
| 1.653089 d | 4129 | 0.284 | 5.594 | 41 | candidate |
| 3.310798 d | 3669 | 0.661 | 5.375 | 21 | alias |
| 1.189922 d | 3019 | 0.353 | 5.307 | 56 | candidate |
| 1.71778 d | 3668 | 0.338 | 5.26 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201754305 d, K2-16 b, K2-16 c subtracted; 3,304 points over 79.9293 d, white noise 377.9 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.95018 d | 4683 | 0.532 | 13.59 | 0 |  (0 transits with data) |
| 22.1379 d | 3800 | 0.793 | 13.43 | 0 |  (0 transits with data) |
| 29.79689 d | 4354 | 0.675 | 13.41 | 0 |  (0 transits with data) |
| 25.81247 d | 3909 | 0.691 | 13.39 | 0 |  (0 transits with data) |
| 18.11732 d | 2365 | 0.875 | 12.31 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

