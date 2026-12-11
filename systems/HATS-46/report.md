# HATS-46

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281541555 | 12 | 2 min | 184,227 | 2458325 to 2461233 |

## HATS-46 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | 54 | 3.19 | 0.11229 +0.00102 −0.00098 | 86.87 +0.11 −0.10 | 0.693 +0.015 −0.017 | 12.71 +0.17 −0.17 | 2.485 +0.027 −0.023 | 12610 +229 −219 | ok, 54 windows |

**All missions on one line:** 54 times over 7.9 yr; T0 2460345.409796 ± 0.000303, P 4.74236873 ± 1.4e-6 d; χ²ᵣ 0.9852, scatter 3.247 min (median error 3.19 min). No flag.

No period stands out in the O − C.

Period change (not significant): -67.72 ± 129 ms/yr (ΔBIC 3.715).

![O − C of HATS-46 b](figures/HATS-46_b_oc.svg)

![HATS-46 b folded, TESS](figures/HATS-46_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-46 b subtracted; 183,320 points over 2907.49 d, white noise 6504 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.66355 d | 3222 | 7.24 | 7.275 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 96.72693 d | 2463 | 5.16 | 7.04 | 3 | alias (single event: one transit carries 68% of the SNR²) |
| 69.26601 d | 2878 | 7.24 | 6.911 | 3 | candidate (single event: one transit carries 72% of the SNR²) |
| 73.96697 d | 2570 | 4.76 | 6.718 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 89.42709 d | 3030 | 5.64 | 6.345 | 2 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

