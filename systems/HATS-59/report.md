# HATS-59

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 437261733 | 6 | 30 min, 2 min | 80,911 | 2458544 to 2461125 |

## HATS-59 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | 25 | 3.65 | 0.11031 +0.00173 −0.00177 | 88.68 +0.69 −0.55 | 0.348 +0.116 −0.173 | 13.84 +0.61 −0.76 | 3.465 +0.051 −0.046 | 12169 +385 −386 | ok, 25 windows |

**All missions on one line:** 25 times over 7.0 yr; T0 2460227.794447 ± 0.000495, P 5.41610995 ± 3.2e-6 d; χ²ᵣ 0.7203, scatter 3.607 min (median error 3.65 min). No flag.

No period stands out in the O − C.

Period change (not significant): 102.5 ± 283 ms/yr (ΔBIC 3.088).

![O − C of HATS-59 b](figures/HATS-59_b_oc.svg)

![HATS-59 b folded, TESS](figures/HATS-59_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-59 b subtracted; 80,561 points over 2581.58 d, white noise 7161 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 7.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.22462 d | 26200 | 0.274 | 13.91 | 1 |  (1 transit with data) |
| 78.89254 d | 24460 | 0.274 | 13.22 | 1 |  (1 transit with data) |
| 41.67908 d | 24440 | 0.274 | 13.21 | 1 |  (1 transit with data) |
| 64.21651 d | 22250 | 0.333 | 12.42 | 1 |  (1 transit with data) |
| 86.88116 d | 22250 | 0.333 | 12.42 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

