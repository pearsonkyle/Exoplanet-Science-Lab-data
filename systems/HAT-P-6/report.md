# HAT-P-6

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 176899385 | 4 | 30 min, 2 min | 36,268 | 2458739 to 2460610 |

## HAT-P-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 0.785 | 0.09059 +0.00037 −0.00043 | 84.60 +0.22 −0.22 | 0.684 +0.015 −0.016 | 7.27 +0.13 −0.13 | 3.464 +0.016 −0.016 | 8206 +67 −77 | ok, 22 windows |

**All missions on one line:** 22 times over 5.1 yr; T0 2459788.203238 ± 0.000123, P 3.85299743 ± 6.6e-7 d; χ²ᵣ 0.3687, scatter 0.4918 min (median error 0.785 min). No flag.

No period stands out in the O − C.

Period change (not significant): 12.46 ± 76.8 ms/yr (ΔBIC 3.065).

![O − C of HAT-P-6 b](figures/HAT-P-6_b_oc.svg)

![HAT-P-6 b folded, TESS](figures/HAT-P-6_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-6 b subtracted; 36,064 points over 1871.62 d, white noise 656.3 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.394891 d | 327.3 | 0.637 | 6.727 | 19 | candidate |
| 2.049796 d | 373.1 | 0.342 | 6.313 | 24 | candidate |
| 1.16696 d | 152.7 | 1.21 | 6.262 | 56 | candidate |
| 9.4829 d | 365.3 | 1.58 | 5.573 | 8 | alias |
| 1.197438 d | 152.6 | 0.939 | 5.491 | 39 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

