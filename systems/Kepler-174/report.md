# Kepler-174

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008017703 | 21 | 29 min, 59 s | 478,242 | 2454965 to 2456415 |

## Kepler-174 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 71 | 68 | 5.78 | 0.03013 +0.00042 −0.00043 | 88.83 +0.11 −0.10 | 0.604 +0.034 −0.038 | 29.56 +1.00 −0.92 | 3.014 +0.035 −0.029 | 908 +26 −26 | ok, 68 windows |

**All missions on one line:** 68 times over 3.9 yr; T0 2455658.136958 ± 0.000483, P 13.98179113 ± 1.8e-5 d; χ²ᵣ 1.168, scatter 6.549 min (median error 5.78 min). No flag.

No period stands out in the O − C.

Period change (not significant): 704 ± 3010 ms/yr (ΔBIC 4.156).

![O − C of Kepler-174 b](figures/Kepler-174_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-174 b folded, Kepler](figures/Kepler-174_b_kepler_fold.svg)

## Kepler-174 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 25 | 25 | 10.6 | 0.02236 +0.00053 −0.00045 | 89.75 +0.13 −0.11 | 0.284 +0.107 −0.147 | 63.89 +1.85 −2.13 | 5.159 +0.098 −0.089 | 500 +24 −20 | ok, 25 windows |

**All missions on one line:** 25 times over 3.7 yr; T0 2455747.769183 ± 0.001360, P 44.00043475 ± 1.5e-4 d; χ²ᵣ 0.88, scatter 10.3 min (median error 10.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): -8061 ± 23300 ms/yr (ΔBIC 3.099).

![O − C of Kepler-174 c](figures/Kepler-174_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-174 c folded, Kepler](figures/Kepler-174_c_kepler_fold.svg)

## Kepler-174 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 4 | 4 | 6.12 | 0.03301 +0.00064 −0.00072 | 89.87 +0.03 −0.02 | 0.456 +0.059 −0.084 | 201.22 +7.18 −6.90 | 8.715 +0.134 −0.121 | 1090 +43 −47 | ok, 4 windows |

**All missions on one line:** 4 times over 2.7 yr; T0 2455691.867650 ± 0.003260, P 247.35499424 ± 2.3e-3 d; χ²ᵣ 2.622, scatter 6.251 min (median error 6.12 min). No flag.

![O − C of Kepler-174 d](figures/Kepler-174_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-174 d folded, Kepler](figures/Kepler-174_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-174 b, Kepler-174 c, Kepler-174 d subtracted; 476,804 points over 1450.04 d, white noise 208.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.040533 d | 45.74 | 0.454 | 5.994 | 291 | candidate |
| 53.8078 d | 170.8 | 1.62 | 5.935 | 19 | candidate |
| 10.31859 d | 74.28 | 1.58 | 5.848 | 99 | alias |
| 1.760885 d | 42.77 | 0.808 | 5.749 | 171 | alias |
| 4.948636 d | 80.79 | 0.62 | 5.648 | 61 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

