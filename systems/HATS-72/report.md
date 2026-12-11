# HATS-72

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 188570092 | 4 | 30 min, 2 min | 41,425 | 2458354 to 2460933 |

## HATS-72 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 12 | 1.05 | 0.10304 +0.00106 −0.00115 | 89.48 +0.21 −0.12 | 0.180 +0.042 −0.073 | 19.84 +0.07 −0.07 | 3.073 +0.021 −0.019 | 10617 +220 −235 | ok, 12 windows |

**All missions on one line:** 12 times over 7.0 yr; T0 2460110.161952 ± 0.000237, P 7.32794807 ± 1.8e-6 d; χ²ᵣ 1.128, scatter 1.177 min (median error 1.05 min). No flag.

No period stands out in the O − C.

Period change (not significant): -48.77 ± 182 ms/yr (ΔBIC 2.404).

![O − C of HATS-72 b](figures/HATS-72_b_oc.svg)

![HATS-72 b folded, TESS](figures/HATS-72_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-72 b subtracted; 41,199 points over 2579.19 d, white noise 2154 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.89246 d | 1202 | 3.35 | 8.516 | 3 | alias (single event: one transit carries 68% of the SNR²) |
| 41.85201 d | 1235 | 3.37 | 8.449 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 53.72918 d | 1651 | 2.74 | 8.436 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 29.38699 d | 1168 | 3.25 | 8.109 | 3 | alias (single event: one transit carries 72% of the SNR²) |
| 28.60658 d | 1139 | 2.96 | 7.445 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 86, 3.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

