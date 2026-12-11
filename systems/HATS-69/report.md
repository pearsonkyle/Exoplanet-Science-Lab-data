# HATS-69

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 467971286 | 8 | 30 min, 2 min | 106,540 | 2458654 to 2461205 |

## HATS-69 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | 79 | 2.77 | 0.10907 +0.00111 −0.00115 | 88.50 +0.64 −0.41 | 0.207 +0.054 −0.087 | 7.89 +0.08 −0.08 | 2.354 +0.017 −0.014 | 11895 +244 −250 | ok, 79 windows |

**All missions on one line:** 79 times over 7.0 yr; T0 2460628.197399 ± 0.000224, P 2.22525441 ± 6.2e-7 d; χ²ᵣ 0.7211, scatter 2.636 min (median error 2.77 min). No flag.

No period stands out in the O − C.

Period change (not significant): 65.69 ± 69.5 ms/yr (ΔBIC 3.476).

![O − C of HATS-69 b](figures/HATS-69_b_oc.svg)

![HATS-69 b folded, TESS](figures/HATS-69_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-69 b subtracted; 106,048 points over 2550.53 d, white noise 7089 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.8731 d | 4798 | 2.35 | 7.09 | 2 | untested (single event: one transit carries 60% of the SNR²) |
| 53.69184 d | 5473 | 1.81 | 6.575 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 99.03195 d | 4551 | 1.82 | 6.531 | 3 | alias (single event: one transit carries 67% of the SNR²) |
| 37.94322 d | 3861 | 1.09 | 6.373 | 5 | candidate |
| 14.95281 d | 2127 | 2.04 | 6.038 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

