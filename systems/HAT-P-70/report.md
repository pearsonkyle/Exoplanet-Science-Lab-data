# HAT-P-70

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399870368 | 4 | 30 min, 2 min, 3 min | 49,148 | 2458438 to 2461062 |

## HAT-P-70 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | 32 | 1.31 | 0.09266 +0.00064 −0.00066 | 84.21 +0.50 −0.44 | 0.548 +0.029 −0.036 | 5.43 +0.13 −0.11 | 3.685 +0.021 −0.019 | 8585 +119 −121 | ok, 32 windows |

**All missions on one line:** 32 times over 7.2 yr; T0 2459740.382940 ± 0.000194, P 2.74432038 ± 5.2e-7 d; χ²ᵣ 1.61, scatter 1.875 min (median error 1.31 min). No flag.

No period stands out in the O − C.

Period change (not significant): 22.02 ± 56.9 ms/yr (ΔBIC 3.224).

![O − C of HAT-P-70 b](figures/HAT-P-70_b_oc.svg)

![HAT-P-70 b folded, TESS](figures/HAT-P-70_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-70 b subtracted; 48,856 points over 2623.77 d, white noise 1109 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 8.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.11008 d | 1946 | 7.85 | 17.42 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 54.7422 d | 2264 | 6.61 | 17.07 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 56.40105 d | 2267 | 6.61 | 17.06 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 40.46162 d | 2267 | 6.61 | 17.06 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 54.11951 d | 2016 | 7.2 | 16.22 | 2 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

