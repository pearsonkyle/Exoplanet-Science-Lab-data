# GJ 806

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 239332587 | 8 | 30 min, 2 min | 131,614 | 2458711 to 2460584 |

## GJ 806 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 213 | 208 | 1.83 | 0.03071 +0.00018 −0.00020 | 87.00 +0.30 −0.29 | 0.377 +0.031 −0.033 | 7.19 +0.10 −0.09 | 0.947 +0.004 −0.004 | 943 +11 −12 | ok, 208 windows |

**All missions on one line:** 208 times over 5.1 yr; T0 2460124.569594 ± 0.000082, P 0.92632418 ± 1.8e-7 d; χ²ᵣ 1.079, scatter 2.212 min (median error 1.83 min). No flag.

No period stands out in the O − C.

Period change (not significant): -20.68 ± 23.5 ms/yr (ΔBIC 4.504).

![O − C of GJ 806 b](figures/GJ_806_b_oc.svg)

![GJ 806 b folded, TESS](figures/GJ_806_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 806 b subtracted; 131,098 points over 1872.93 d, white noise 569.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6119297 d | 47.23 | 1.56 | 7.724 | 322 | threshold |
| 1.01989 d | 54.15 | 1.57 | 6.957 | 198 | candidate |
| 0.8150027 d | 39.75 | 2.21 | 6.811 | 249 | alias |
| 1.427841 d | 64.87 | 1.24 | 6.249 | 134 | alias |
| 1.631825 d | 58.75 | 1.59 | 5.947 | 121 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

