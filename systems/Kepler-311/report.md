# Kepler-311

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010055126 | 16 | 29 min, 59 s | 114,970 | 2454965 to 2456424 |

## Kepler-311 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 133 | folded (SNR 27.2) | — | 0.01274 +0.00026 −0.00025 | 89.52 +0.34 −0.41 | 0.132 +0.111 −0.093 | 15.93 +0.25 −0.32 | 4.410 +0.045 −0.059 | 162 +7 −6 | ok, 139 windows |

Kepler: too shallow to time transit by transit; all 150 transits folded at one period: T0 2455696.63353 ± 0.00367, P 9.1761679 ± 0.0000799 d, 161 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-311 b folded, Kepler](figures/Kepler-311_b_kepler_fold.svg)

## Kepler-311 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 62 | folded (SNR 15.2) | — | 0.01143 +0.00042 −0.00046 | 88.93 +0.22 −0.19 | 0.511 +0.069 −0.088 | 27.46 +1.25 −1.12 | 4.790 +0.155 −0.150 | 131 +10 −10 | ok, 65 windows |

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455696.60408 ± 0.00422, P 19.7383251 ± 0.000198 d, 122 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-311 c folded, Kepler](figures/Kepler-311_c_kepler_fold.svg)

## Kepler-311 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | 4 | 39.6 | 0.01622 +0.00062 −0.00068 | 89.89 +0.07 −0.06 | 0.270 +0.136 −0.169 | 142.22 +4.91 −5.08 | 12.113 +0.401 −0.347 | 263 +20 −21 | ok, 4 windows |

**All missions on one line:** 4 times over 3.2 yr; T0 2456023.416535 ± 0.012600, P 232.04608587 ± 7.1e-3 d; χ²ᵣ 1.192, scatter 40.35 min (median error 39.6 min). No flag.

![O − C of Kepler-311 d](figures/Kepler-311_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-311 d folded, Kepler](figures/Kepler-311_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-311 b, Kepler-311 c, Kepler-311 d subtracted; 114,636 points over 1459.45 d, white noise 179.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.56941 d | 38.34 | 6.44 | 5.392 | 62 | unstable |
| 3.81704 d | 43.54 | 0.919 | 5.3 | 9 | alias |
| 4.229152 d | 48.45 | 0.808 | 5.245 | 9 | alias |
| 7.448428 d | 55.41 | 1.06 | 5.226 | 28 | alias |
| 2.849713 d | 34.52 | 1 | 5.114 | 32 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

