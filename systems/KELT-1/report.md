# KELT-1

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 432549364 | 3 | 2 min | 47,559 | 2458765 to 2460610 |

## KELT-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | 54 | 0.894 | 0.07863 +0.00039 −0.00039 | 85.82 +1.97 −1.16 | 0.258 +0.065 −0.118 | 3.56 +0.08 −0.07 | 2.761 +0.011 −0.010 | 6183 +62 −62 | ok, 54 windows |

**All missions on one line:** 54 times over 5.0 yr; T0 2459819.883576 ± 0.000084, P 1.21749381 ± 1.4e-7 d; χ²ᵣ 0.7635, scatter 0.8192 min (median error 0.894 min). No flag.

No period stands out in the O − C.

Period change (not significant): 34.67 ± 16.6 ms/yr (ΔBIC -0.3633).

![O − C of KELT-1 b](figures/KELT-1_b_oc.svg)

![KELT-1 b folded, TESS](figures/KELT-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-1 b subtracted; 47,341 points over 1845.61 d, white noise 1151 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6077338 d | 262.8 | 7.23 | 10.33 | 114 | alias |
| 1.217502 d | 419 | 5.57 | 9.827 | 56 | residue |
| 2.426915 d | 390.4 | 5.93 | 6.972 | 29 | alias |
| 1.817103 d | 337.8 | 5.85 | 6.658 | 38 | alias |
| 0.614913 d | 177 | 6.43 | 6.395 | 112 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

