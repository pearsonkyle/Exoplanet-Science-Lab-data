# HAT-P-64

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 455036659 | 3 | 30 min, 10 min, 2 min | 29,226 | 2458438 to 2461046 |

## HAT-P-64 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 20 | 2.22 | 0.09748 +0.00079 −0.00083 | 87.48 +0.78 −0.56 | 0.296 +0.060 −0.088 | 6.73 +0.15 −0.13 | 4.835 +0.027 −0.029 | 9503 +155 −160 | ok, 20 windows |

**All missions on one line:** 20 times over 7.1 yr; T0 2459931.398051 ± 0.000425, P 4.00723173 ± 1.5e-6 d; χ²ᵣ 1.494, scatter 2.521 min (median error 2.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): -159.2 ± 194 ms/yr (ΔBIC 1.992).

![O − C of HAT-P-64 b](figures/HAT-P-64_b_oc.svg)

![HAT-P-64 b folded, TESS](figures/HAT-P-64_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-64 b subtracted; 29,024 points over 2607.82 d, white noise 2471 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.70807 d | 1653 | 3.86 | 6.905 | 3 | candidate |
| 2.154192 d | 588.6 | 2.05 | 6.789 | 36 | alias |
| 1.039252 d | 580.9 | 0.748 | 6.263 | 58 | alias |
| 0.7151497 d | 462.7 | 0.796 | 6.237 | 81 | candidate |
| 2.308254 d | 669 | 1.24 | 6.235 | 31 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

