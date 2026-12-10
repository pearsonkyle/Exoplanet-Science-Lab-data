# HAT-P-3

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 311035838 | 4 | 2 min | 53,515 | 2458739 to 2460395 |

## HAT-P-3 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | 25 | 0.62 | 0.10964 +0.00069 −0.00088 | 86.44 +0.22 −0.17 | 0.610 +0.018 −0.026 | 9.83 +0.20 −0.16 | 2.097 +0.011 −0.011 | 12020 +152 −193 | ok, 25 windows |

**All missions on one line:** 25 times over 4.5 yr; T0 2459307.799663 ± 0.000093, P 2.89973821 ± 4.6e-7 d; χ²ᵣ 1.139, scatter 0.6578 min (median error 0.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): -35.81 ± 66.5 ms/yr (ΔBIC 2.889).

![O − C of HAT-P-3 b](figures/HAT-P-3_b_oc.svg)

![HAT-P-3 b folded, TESS](figures/HAT-P-3_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-3 b subtracted; 53,301 points over 1656.09 d, white noise 1467 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 6.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.053269 d | 230.6 | 1.63 | 5.855 | 37 | candidate |
| 4.051267 d | 481.9 | 0.689 | 5.822 | 20 | candidate |
| 1.4185 d | 214.2 | 1.26 | 5.652 | 53 | candidate |
| 4.262345 d | 489.9 | 0.657 | 5.328 | 17 | candidate |
| 1.146891 d | 191.5 | 0.885 | 4.753 | 66 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

