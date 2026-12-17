# Kepler-265

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122445076 | 2 | 2 min | 34,356 | 2460480 to 2460533 |
| Kepler | kplr005956342 | 16 | 29 min, 59 s | 92,578 | 2454965 to 2456415 |

## Kepler-265 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 187 | folded (SNR 14.9) | — | 0.01447 +0.00051 −0.00044 | 89.31 +0.48 −0.61 | 0.175 +0.142 −0.120 | 14.39 +0.37 −0.44 | 3.612 +0.067 −0.070 | 209 +15 −13 | ok, 184 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455690.86933 ± 0.00319, P 6.8461930 ± 0.0000522 d, 192 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-265 b folded, Kepler](figures/Kepler-265_b_kepler_fold.svg)

## Kepler-265 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.76) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | folded (SNR 23.2) | — | 0.02066 +0.00053 −0.00055 | 89.40 +0.36 −0.34 | 0.292 +0.136 −0.173 | 27.38 +1.09 −1.31 | 4.629 +0.102 −0.110 | 427 +22 −22 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 81 transits folded at one period: T0 2455691.55214 ± 0.0039, P 17.0289758 ± 0.000159 d, 431 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-265 c folded, Kepler](figures/Kepler-265_c_kepler_fold.svg)

## Kepler-265 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.04) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | folded (SNR 10.2) | — | 0.02244 +0.00132 −0.00134 | 89.00 +0.07 −0.07 | 0.886 +0.018 −0.020 | 50.56 +2.75 −2.62 | 3.320 +0.165 −0.145 | 504 +61 −58 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 32 transits folded at one period: T0 2455689.36146 ± 0.00321, P 43.1310904 ± 0.00033 d, 371 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-265 d folded, Kepler](figures/Kepler-265_d_kepler_fold.svg)

## Kepler-265 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.38) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 10.6) | — | 0.01842 +0.00096 −0.00092 | 89.71 +0.15 −0.13 | 0.356 +0.134 −0.181 | 68.85 +3.06 −3.25 | 7.163 +0.256 −0.302 | 339 +36 −33 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 21 transits folded at one period: T0 2455705.03542 ± 0.00711, P 67.8311562 ± 0.00115 d, 334 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-265 e folded, Kepler](figures/Kepler-265_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-265 b, Kepler-265 c, Kepler-265 d, Kepler-265 e subtracted; 34,148 points over 53.2491 d, white noise 39280 ppm; periods 0.5 to 26.625 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.687023 d | 31490 | 0.458 | 5.999 | 5 | alias |
| 10.16658 d | 13270 | 2.22 | 5.47 | 5 | alias |
| 0.6701077 d | 7823 | 0.416 | 5.433 | 74 | candidate |
| 0.9963805 d | 7900 | 0.553 | 5.228 | 50 | candidate |
| 0.6802296 d | 9426 | 0.242 | 4.854 | 69 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-265 b, Kepler-265 c, Kepler-265 d, Kepler-265 e subtracted; 92,298 points over 1450.04 d, white noise 422.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.30121 d | 174.1 | 3.01 | 6.189 | 48 | alias |
| 3.182557 d | 95.9 | 0.992 | 5.613 | 16 | candidate |
| 6.365128 d | 138.1 | 0.865 | 5.376 | 4 | unstable |
| 5.996979 d | 122.9 | 0.998 | 5.272 | 10 | candidate |
| 4.643009 d | 117.8 | 0.849 | 5.247 | 5 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

