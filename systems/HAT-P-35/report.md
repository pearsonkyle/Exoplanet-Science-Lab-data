# HAT-P-35

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 455096220 | 4 | 2 min | 66,064 | 2458492 to 2460717 |

## HAT-P-35 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | 25 | 1.93 | 0.09103 +0.00080 −0.00091 | 86.68 +0.74 −0.63 | 0.432 +0.064 −0.084 | 7.31 +0.27 −0.24 | 3.905 +0.029 −0.028 | 8287 +146 −165 | ok, 25 windows |

**All missions on one line:** 25 times over 6.1 yr; T0 2459644.685390 ± 0.000271, P 3.64665741 ± 1.2e-6 d; χ²ᵣ 1.014, scatter 1.853 min (median error 1.93 min). No flag.

No period stands out in the O − C.

Period change (not significant): -68.07 ± 116 ms/yr (ΔBIC 2.87).

![O − C of HAT-P-35 b](figures/HAT-P-35_b_oc.svg)

![HAT-P-35 b folded, TESS](figures/HAT-P-35_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-35 b subtracted; 65,820 points over 2225.33 d, white noise 2883 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.73609 d | 810.6 | 4.56 | 5.694 | 4 | candidate |
| 2.336199 d | 390.9 | 1.66 | 5.37 | 40 | candidate |
| 1.337153 d | 389.9 | 0.931 | 5.336 | 71 | alias |
| 5.617459 d | 637.8 | 1.56 | 5.2 | 15 | candidate |
| 6.530817 d | 637.1 | 1.34 | 4.979 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

