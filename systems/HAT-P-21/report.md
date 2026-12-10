# HAT-P-21

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 17993892 | 2 | 2 min | 31,817 | 2458900 to 2459636 |

## HAT-P-21 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 10 | 1.38 | 0.09182 +0.00113 −0.00134 | 86.82 +0.48 −0.42 | 0.592 +0.049 −0.064 | 9.18 +0.44 −0.38 | 3.780 +0.038 −0.042 | 8431 +209 −245 | ok, 10 windows |

**All missions on one line:** 10 times over 2.0 yr; T0 2459269.384008 ± 0.000320, P 4.12448573 ± 3.7e-6 d; χ²ᵣ 1.142, scatter 1.317 min (median error 1.38 min). No flag.

No period stands out in the O − C.

Period change (not significant): -23470 ± 15300 ms/yr (ΔBIC -0.3906).

![O − C of HAT-P-21 b](figures/HAT-P-21_b_oc.svg)

![HAT-P-21 b folded, TESS](figures/HAT-P-21_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-21 b subtracted; 31,726 points over 735.534 d, white noise 1829 ppm; periods 0.5 to 35.594 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.858848 d | 625.1 | 4.01 | 6.425 | 8 | unstable (single event: one transit carries 62% of the SNR²) |
| 18.2739 d | 1464 | 1.11 | 5.839 | 3 | candidate |
| 7.586824 d | 693.7 | 3.05 | 5.56 | 6 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 94, 3.9σ; another planet's transit or a gap's edge?)) |
| 9.893678 d | 873.4 | 1.82 | 5.197 | 5 | candidate |
| 5.598267 d | 646.5 | 1.69 | 5.168 | 9 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

