# HD 21520

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 404518509 | 7 | 2 min | 119,912 | 2458386 to 2461260 |

## HD 21520 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 5.34 | 0.02414 +0.00049 −0.00050 | 89.32 +0.16 −0.12 | 0.423 +0.060 −0.090 | 35.67 +1.17 −1.13 | 5.028 +0.082 −0.077 | 583 +24 −24 | ok, 7 windows |

**All missions on one line:** 7 times over 7.8 yr; T0 2460265.699446 ± 0.001160, P 25.12919085 ± 2.9e-5 d; χ²ᵣ 0.8177, scatter 4.132 min (median error 5.34 min). No flag.

![O − C of HD 21520 b](figures/HD_21520_b_oc.svg)

![HD 21520 b folded, TESS](figures/HD_21520_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 21520 b, TOI-4320.02 subtracted; 119,261 points over 2874.37 d, white noise 502.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.56553 d | 143.8 | 8.09 | 6.695 | 3 | candidate |
| 87.13105 d | 157.8 | 8.09 | 6.065 | 2 | alias (single event: one transit carries 54% of the SNR²) |
| 17.33659 d | 182.1 | 1.54 | 5.581 | 8 | candidate |
| 11.96804 d | 125.1 | 1.66 | 5.385 | 15 | candidate |
| 18.05802 d | 105.6 | 3.5 | 5.346 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

