# KELT-7

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 367366318 | 9 | 2 min | 123,996 | 2458816 to 2461062 |

## KELT-7 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 66 | 66 | 0.327 | 0.08991 +0.00017 −0.00017 | 83.52 +0.08 −0.08 | 0.617 +0.005 −0.005 | 5.47 +0.02 −0.02 | 3.469 +0.004 −0.004 | 8083 +30 −30 | ok, 66 windows |

**All missions on one line:** 66 times over 6.1 yr; T0 2459822.912306 ± 0.000037, P 2.73476581 ± 1.9e-7 d; χ²ᵣ 1.658, scatter 0.5744 min (median error 0.327 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -7.554 ± 17.9 ms/yr (ΔBIC 3.895).

![O − C of KELT-7 b](figures/KELT-7_b_oc.svg)

![KELT-7 b folded, TESS](figures/KELT-7_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-7 b subtracted; 123,365 points over 2246.35 d, white noise 414.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.38252 d | 82.36 | 9.16 | 6.285 | 132 | alias |
| 1.344623 d | 82.12 | 4.62 | 5.225 | 131 | alias |
| 1.236867 d | 65.04 | 6.39 | 4.666 | 149 | alias |
| 1.249559 d | 60.28 | 6.95 | 4.367 | 143 | alias |
| 36.30829 d | 250.2 | 7.32 | 3.927 | 6 |  (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

