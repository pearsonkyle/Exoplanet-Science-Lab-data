# Kepler-282

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164779321 | 4 | 2 min | 69,733 | 2460313 to 2460559 |
| Kepler | kplr008609450 | 17 | 29 min, 59 s | 98,725 | 2454965 to 2456424 |

## Kepler-282 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.66) | — | — | — | — | — | — | — | not run |
| Kepler | 137 | folded (SNR 7.92) | — | 0.00970 +0.00052 −0.00058 | 89.42 +0.41 −0.53 | 0.159 +0.138 −0.112 | 15.54 +0.59 −0.60 | 4.483 +0.184 −0.182 | 94 +10 −11 | ok, 137 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 149 transits folded at one period: T0 2455690.23684 ± 0.00621, P 9.2203667 ± 0.000136 d, 86.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-282 b folded, Kepler](figures/Kepler-282_b_kepler_fold.svg)

## Kepler-282 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.17) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 8.32) | — | 0.01079 +0.00065 −0.00060 | 89.43 +0.39 −0.50 | 0.206 +0.173 −0.139 | 20.46 +0.87 −0.77 | 4.982 +0.233 −0.270 | 116 +14 −13 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455697.63290 ± 0.00663, P 13.6396538 ± 0.000215 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-282 c folded, Kepler](figures/Kepler-282_c_kepler_fold.svg)

## Kepler-282 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.79) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 26.2) | — | 0.02078 +0.00045 −0.00045 | 89.58 +0.28 −0.28 | 0.232 +0.142 −0.151 | 31.18 +0.84 −1.23 | 6.019 +0.089 −0.074 | 432 +19 −18 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 56 transits folded at one period: T0 2455697.44126 ± 0.00521, P 24.8055885 ± 0.000307 d, 423 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-282 d folded, Kepler](figures/Kepler-282_d_kepler_fold.svg)

## Kepler-282 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | 25 | 16.7 | 0.02741 +0.00053 −0.00057 | 89.34 +0.13 −0.12 | 0.536 +0.063 −0.082 | 46.16 +2.28 −2.20 | 6.437 +0.111 −0.114 | 751 +29 −31 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 25 times over 3.9 yr; T0 2455570.830644 ± 0.002750, P 44.34711017 ± 3.0e-4 d; χ²ᵣ 1.716, scatter 21.69 min (median error 16.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 19010 ± 48600 ms/yr (ΔBIC 2.957).

![O − C of Kepler-282 e](figures/Kepler-282_e_oc.svg)

**Velocities:** no velocities.

![Kepler-282 e folded, Kepler](figures/Kepler-282_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-282 b, Kepler-282 c, Kepler-282 d, Kepler-282 e subtracted; 69,384 points over 246.343 d, white noise 26900 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6769862 d | 4643 | 0.384 | 6.263 | 144 | candidate |
| 15.5173 d | 12960 | 1.32 | 5.788 | 5 | candidate |
| 0.5618458 d | 4614 | 0.241 | 5.443 | 174 | candidate |
| 7.543529 d | 11160 | 0.464 | 5.167 | 14 | candidate |
| 8.143681 d | 6707 | 1.44 | 4.964 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-282 b, Kepler-282 c, Kepler-282 d, Kepler-282 e subtracted; 98,371 points over 1459.46 d, white noise 352.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.8902 d | 623.5 | 0.766 | 7.016 | 1 |  (1 transit with data) |
| 39.37844 d | 269.9 | 1.33 | 6.365 | 20 | unstable |
| 4.060154 d | 109.6 | 0.635 | 5.56 | 6 | alias |
| 5.089912 d | 98.86 | 0.875 | 5.254 | 5 | alias |
| 2.635087 d | 80.83 | 0.648 | 5.127 | 10 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

