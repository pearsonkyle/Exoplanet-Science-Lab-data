# HAT-P-65

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 283419843 | 2 | 2 min | 30,201 | 2459797 to 2460559 |

## HAT-P-65 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 16 | 2.42 | 0.10006 +0.00097 −0.00099 | 88.63 +0.93 −1.15 | 0.124 +0.099 −0.084 | 5.16 +0.05 −0.07 | 4.239 +0.029 −0.031 | 10012 +195 −196 | ok, 16 windows |

**All missions on one line:** 16 times over 2.1 yr; T0 2460226.314341 ± 0.000446, P 2.60544718 ± 3.2e-6 d; χ²ᵣ 1.08, scatter 2.602 min (median error 2.42 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6443 ± 13000 ms/yr (ΔBIC 2.508).

![O − C of HAT-P-65 b](figures/HAT-P-65_b_oc.svg)

![HAT-P-65 b folded, TESS](figures/HAT-P-65_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-65 b subtracted; 30,049 points over 762.103 d, white noise 4272 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 3.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.03526 d | 1468 | 0.856 | 5.5 | 15 | unstable |
| 2.430272 d | 1355 | 0.656 | 5.251 | 20 | residue |
| 4.961896 d | 594.4 | 6.51 | 5.224 | 10 | alias |
| 0.596986 d | 740.5 | 0.609 | 5.141 | 69 | candidate |
| 0.6080779 d | 909 | 0.364 | 4.983 | 72 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

