# K2-407

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 422685031 | 1 | 2 min | 12,586 | 2460775 to 2460800 |
| K2 | ktwo249403651 | 1 | 29 min | 3,821 | 2457989 to 2458077 |

## K2-407 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| K2 | 16 | folded (SNR 12.2) | — | 0.01119 +0.00077 −0.00069 | 88.67 +0.92 −1.44 | 0.287 +0.247 −0.194 | 12.10 +0.87 −1.21 | 3.003 +0.150 −0.206 | 125 +18 −15 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 17 transits folded at one period: T0 2458033.04347 ± 0.00279, P 4.9420132 ± 0.000543 d, 195 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-407 b folded, K2](figures/K2-407_b_k2_fold.svg)

## K2-407 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| K2 | 9 | folded (SNR 10.7) | — | 0.01368 +0.00065 −0.00069 | 89.15 +0.60 −0.89 | 0.278 +0.230 −0.192 | 18.38 +1.16 −1.79 | 3.688 +0.184 −0.142 | 187 +18 −19 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 9 transits folded at one period: T0 2458034.54539 ± 0.00371, P 9.2230118 ± 0.00135 d, 181 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-407 c folded, K2](figures/K2-407_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-407 b, K2-407 c subtracted; 12,514 points over 24.244 d, white noise 4070 ppm; periods 0.5 to 11.646 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.898892 d | 1675 | 3.96 | 5.453 | 3 | unstable (single event: one transit carries 60% of the SNR²) |
| 0.8729831 d | 1182 | 0.664 | 4.989 | 21 | candidate |
| 11.19435 d | 3122 | 0.982 | 4.954 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 4.512277 d | 2095 | 0.809 | 4.784 | 5 | candidate |
| 1.648969 d | 1748 | 0.486 | 4.763 | 12 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-407 b, K2-407 c subtracted; 3,729 points over 87.816 d, white noise 86.43 ppm; periods 0.5 to 43.908 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.42321 d | 1660 | 0.964 | 17.07 | 0 |  (0 transits with data) |
| 33.62396 d | 841.8 | 1.89 | 16.43 | 1 | threshold (1 transit with data) |
| 42.77199 d | 3958 | 0.752 | 15.83 | 0 |  (0 transits with data) |
| 38.19892 d | 1981 | 1.03 | 15.71 | 0 | residue (0 transits with data) |
| 37.48862 d | 2019 | 1.22 | 15.64 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

