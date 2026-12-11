# HD 6061

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352413427 | 3 | 2 min | 45,589 | 2458765 to 2460610 |

## HD 6061 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 12 | 5.48 | 0.02186 +0.00038 −0.00039 | 89.62 +0.27 −0.41 | 0.083 +0.089 −0.060 | 12.52 +0.14 −0.17 | 3.259 +0.039 −0.033 | 478 +17 −17 | ok, 12 windows |

**All missions on one line:** 12 times over 5.0 yr; T0 2459836.443750 ± 0.001160, P 5.25448040 ± 9.5e-6 d; χ²ᵣ 1.658, scatter 6.926 min (median error 5.48 min). No flag.

No period stands out in the O − C.

Period change (not significant): 793.8 ± 969 ms/yr (ΔBIC 1.372).

![O − C of HD 6061 b](figures/HD_6061_b_oc.svg)

![HD 6061 b folded, TESS](figures/HD_6061_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 6061 b subtracted; 45,356 points over 1845.62 d, white noise 442.9 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.02648 d | 198.5 | 8.28 | 6.542 | 3 | candidate |
| 8.53905 d | 124.1 | 6.17 | 5.631 | 8 | candidate |
| 4.652743 d | 95.86 | 5.48 | 5.384 | 14 | alias |
| 3.42083 d | 110.9 | 2.11 | 4.774 | 19 | candidate |
| 0.5218867 d | 65.33 | 0.633 | 4.528 | 121 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

