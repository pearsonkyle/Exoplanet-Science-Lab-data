# HATS-4

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 59843967 | 6 | 2 min | 89,807 | 2458468 to 2461345 |

## HATS-4 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | 53 | 1.81 | 0.11907 +0.00103 −0.00109 | 88.87 +0.72 −0.68 | 0.168 +0.098 −0.107 | 8.47 +0.11 −0.16 | 2.549 +0.016 −0.015 | 14177 +246 −259 | ok, 53 windows |

**All missions on one line:** 53 times over 7.9 yr; T0 2460323.349017 ± 0.000175, P 2.51672701 ± 3.9e-7 d; χ²ᵣ 1.053, scatter 1.93 min (median error 1.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): 0.9857 ± 41 ms/yr (ΔBIC 3.97).

![O − C of HATS-4 b](figures/HATS-4_b_oc.svg)

![HATS-4 b folded, TESS](figures/HATS-4_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-4 b subtracted; 88,957 points over 2876.97 d, white noise 5234 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 6.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.166846 d | 902.5 | 1.01 | 6.316 | 62 | unstable |
| 8.375615 d | 1492 | 1.24 | 6.268 | 18 | candidate |
| 0.987816 d | 454 | 1.57 | 5.74 | 132 | alias |
| 4.535585 d | 1176 | 0.893 | 5.401 | 29 | alias |
| 3.312144 d | 1488 | 0.429 | 5.244 | 36 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

