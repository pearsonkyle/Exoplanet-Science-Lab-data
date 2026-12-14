# Kepler-124

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399860218 | 9 | 2 min | 152,557 | 2459391 to 2460559 |
| Kepler | kplr011288051 | 15 | 29 min, 59 s | 208,170 | 2454965 to 2456424 |

## Kepler-124 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 1.68) | — | — | — | — | — | — | — | not run |
| Kepler | 267 | folded (SNR 16.5) | — | 0.01017 +0.00030 −0.00035 | 89.57 +0.29 −0.49 | 0.092 +0.105 −0.062 | 12.10 +0.42 −0.41 | 2.158 +0.076 −0.073 | 104 +6 −7 | ok, 227 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 289 transits folded at one period: T0 2455694.41925 ± 0.00196, P 3.4104651 ± 0.0000159 d, 105 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-124 b folded, Kepler](figures/Kepler-124_b_kepler_fold.svg)

## Kepler-124 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | part by part | — | 0.05176 +0.00240 −0.00254 | 89.78 +0.16 −0.21 | 0.124 +0.117 −0.089 | 32.53 +0.78 −0.80 | 3.421 +0.068 −0.073 | 2679 +254 −257 | ok, 17 windows |
| Kepler | 65 | 61 | 8.23 | 0.02469 +0.00036 −0.00033 | 89.85 +0.11 −0.16 | 0.081 +0.082 −0.057 | 30.04 +0.47 −0.47 | 3.582 +0.047 −0.048 | 609 +18 −16 | ok, 61 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459783.43161 ± null, P 14.0085215 ± 0.0295 d, 986 ppm in the fold.

**All missions on one line:** 61 times over 3.9 yr; T0 2455628.220496 ± 0.000827, P 13.82141858 ± 2.6e-5 d; χ²ᵣ 1.371, scatter 9.946 min (median error 8.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): 437.8 ± 4600 ms/yr (ΔBIC 4.098).

![O − C of Kepler-124 c](figures/Kepler-124_c_oc.svg)

![Kepler-124 c folded, TESS](figures/Kepler-124_c_tess_fold.svg)

![Kepler-124 c folded, Kepler](figures/Kepler-124_c_kepler_fold.svg)

## Kepler-124 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 16) | — | 0.01478 +0.00051 −0.00051 | 89.81 +0.13 −0.16 | 0.185 +0.156 −0.125 | 57.55 +1.78 −2.31 | 4.054 +0.119 −0.089 | 218 +15 −15 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455698.70418 ± 0.00355, P 30.9503655 ± 0.000261 d, 224 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-124 d folded, Kepler](figures/Kepler-124_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-124 b, Kepler-124 c, Kepler-124 d subtracted; 151,798 points over 1168.55 d, white noise 9318 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.30882 d | 5849 | 1.43 | 6.391 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 4.246429 d | 2790 | 0.345 | 6.016 | 50 | candidate |
| 87.45804 d | 6129 | 1.43 | 5.582 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 1.758469 d | 1247 | 0.524 | 5.235 | 124 | candidate |
| 5.311114 d | 2500 | 0.363 | 4.955 | 40 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-124 b, Kepler-124 c, Kepler-124 d subtracted; 207,605 points over 1459.45 d, white noise 201.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.326053 d | 40.48 | 1.94 | 5.907 | 268 | alias |
| 18.67305 d | 135.5 | 0.939 | 5.786 | 5 | candidate |
| 1.383358 d | 53.84 | 0.395 | 5.596 | 83 | candidate |
| 1.308903 d | 54.17 | 0.356 | 5.486 | 89 | alias |
| 1.100684 d | 47.05 | 0.396 | 5.458 | 107 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

