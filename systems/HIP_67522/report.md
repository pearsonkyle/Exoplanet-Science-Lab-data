# HIP 67522

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 166527623 | 5 | 2 min | 80,357 | 2458600 to 2461151 |

## HIP 67522 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 11 | 13.4 | 0.12943 +0.00201 −0.00000 | 89.71 +0.28 −0.06 | 0.047 +0.009 −0.045 | 9.28 +0.01 −0.01 | 6.585 +0.000 −0.000 | 16751 +525 −0 | ok, not converged, 11 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 11 times over 6.9 yr; T0 2460044.713445 ± 0.088400, P 6.95917296 ± 6.6e-4 d; χ²ᵣ 1300, scatter 362.2 min (median error 13.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 75580 ± 65100 ms/yr (ΔBIC -1748).

![O − C of HIP 67522 b](figures/HIP_67522_b_oc.svg)

![HIP 67522 b folded, TESS](figures/HIP_67522_b_tess_fold.svg)

## HIP 67522 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 18.2 | 0.10783 +0.00195 −0.00184 | 89.84 +0.11 −0.19 | 0.044 +0.049 −0.030 | 15.15 +0.27 −0.24 | 8.049 +0.132 −0.148 | 11627 +424 −394 | ok, not converged, 6 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

TESS fit: rprs sits at the edge of its prior.

**All missions on one line:** 6 times over 6.9 yr; T0 2459333.718097 ± 0.119000, P 14.33073149 ± 1.9e-3 d; χ²ᵣ 722, scatter 416.3 min (median error 18.2 min). Flags: excess scatter.

![O − C of HIP 67522 c](figures/HIP_67522_c_oc.svg)

![HIP 67522 c folded, TESS](figures/HIP_67522_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 67522 b, HIP 67522 c subtracted; 77,393 points over 2550.7 d, white noise 728.8 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.416889 d | 9443 | 6.02 | 8.485 | 80 | candidate |
| 1.431784 d | 9162 | 6.05 | 8.264 | 80 | candidate |
| 2.811386 d | 11250 | 7.54 | 7.397 | 40 | alias |
| 2.840801 d | 10390 | 7.56 | 7.081 | 41 | alias |
| 4.244322 d | 11170 | 4.31 | 5.479 | 28 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

