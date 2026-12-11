# HAT-P-61

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 259506033 | 4 | 30 min, 2 min | 40,743 | 2458816 to 2460663 |

## HAT-P-61 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 41 | 2.26 | 0.10697 +0.00093 −0.00103 | 83.67 +0.19 −0.20 | 0.761 +0.013 −0.014 | 6.90 +0.11 −0.10 | 1.705 +0.023 −0.021 | 11443 +199 −219 | ok, 41 windows |

**All missions on one line:** 41 times over 5.1 yr; T0 2460023.652682 ± 0.000262, P 1.90231461 ± 8.8e-7 d; χ²ᵣ 0.8141, scatter 2.402 min (median error 2.26 min). No flag.

No period stands out in the O − C.

Period change (not significant): -54.96 ± 92.1 ms/yr (ΔBIC 3.358).

![O − C of HAT-P-61 b](figures/HAT-P-61_b_oc.svg)

![HAT-P-61 b folded, TESS](figures/HAT-P-61_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-61 b subtracted; 40,478 points over 1846.69 d, white noise 4420 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 5.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.98726 d | 3464 | 3.83 | 8.909 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 36.78981 d | 3464 | 3.83 | 8.909 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 44.14777 d | 3464 | 3.83 | 8.907 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 40.87757 d | 3463 | 3.83 | 8.903 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 39.41765 d | 3464 | 3.83 | 8.903 | 2 | alias (single event: one transit carries 70% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

