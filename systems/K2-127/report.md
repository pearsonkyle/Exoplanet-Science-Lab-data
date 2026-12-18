# K2-127

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 187309502 | 1 | 2 min | 11,424 | 2460775 to 2460799 |
| K2 | ktwo212554013 | 2 | 29 min, 59 s | 99,124 | 2457217 to 2458247 |

## K2-127 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | folded (SNR 8.5) | — | 0.11945 +0.01240 −0.00955 | 85.19 +0.59 −0.58 | 0.770 +0.067 −0.072 | 9.16 +0.43 −0.37 | 2.432 +0.151 −0.146 | 14269 +3117 −2191 | ok, 5 windows |
| K2 | 40 | 38 | 1.13 | — | — | — | — | — | — | no posterior, 38 windows |

TESS: too shallow to time transit by transit; all 7 transits folded at one period: T0 2460786.98451 ± 0.00263, P 3.5867879 ± 0.00138 d, 11300 ppm in the fold.

K2 fit: The sampler stopped (time limit reached) with 2.6 effective samples: no uncertainties can be given. Run it for longer.

**All missions on one line:** 38 times over 2.8 yr; T0 2457719.095145 ± 0.000123, P 3.58818314 ± 9.2e-7 d; χ²ᵣ 0.8116, scatter 3.534 min (median error 1.13 min). No flag.

No period stands out in the O − C.

Period change (not significant): 427.6 ± 1360 ms/yr (ΔBIC 3.539).

![O − C of K2-127 b](figures/K2-127_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 39 times over 9.794 yr (K2 38, TESS 1): dP/dt -163.6 ± 171 ms/yr (ΔBIC 2.75). No flag; Q′★ above 1.0e+1 (95%) if the planet raises the tide.

![All published times of K2-127 b](figures/K2-127_b_baseline.svg)

![K2-127 b folded, TESS](figures/K2-127_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-127 b subtracted; 11,349 points over 23.6735 d, white noise 17660 ppm; periods 0.5 to 10.504 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.290495 d | 8681 | 0.754 | 5.493 | 7 | candidate |
| 1.391119 d | 10610 | 0.317 | 5.473 | 11 | candidate |
| 5.516821 d | 12840 | 0.591 | 5.432 | 4 | candidate |
| 2.129996 d | 11650 | 0.36 | 5.115 | 7 | candidate |
| 0.6366641 d | 7708 | 0.222 | 5.037 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-127 b subtracted; 98,551 points over 1029.09 d, white noise 1105 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 9.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.34261 d | 32120 | 0.874 | 47.87 | 1 |  (1 transit with data) |
| 72.29366 d | 32120 | 0.874 | 47.87 | 1 |  (1 transit with data) |
| 92.01082 d | 30860 | 0.967 | 47.43 | 1 |  (1 transit with data) |
| 77.85531 d | 31230 | 0.967 | 47.03 | 1 |  (1 transit with data) |
| 67.40846 d | 31560 | 0.606 | 45.32 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

