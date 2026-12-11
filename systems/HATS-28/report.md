# HATS-28

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 6663331 | 4 | 2 min | 61,697 | 2458657 to 2461205 |

## HATS-28 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | 28 | 2.81 | 0.13022 +0.00165 −0.00182 | 86.30 +0.37 −0.34 | 0.626 +0.035 −0.043 | 9.70 +0.36 −0.33 | 2.367 +0.036 −0.036 | 16957 +431 −472 | ok, 28 windows |

**All missions on one line:** 28 times over 7.0 yr; T0 2460224.896267 ± 0.000363, P 3.18107017 ± 1.2e-6 d; χ²ᵣ 1.005, scatter 2.798 min (median error 2.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): 234.7 ± 128 ms/yr (ΔBIC -0.07381).

![O − C of HATS-28 b](figures/HATS-28_b_oc.svg)

![HATS-28 b folded, TESS](figures/HATS-28_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-28 b subtracted; 61,397 points over 2547.49 d, white noise 8275 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.24419 d | 9314 | 1.28 | 8.184 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 47, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (14713 and 5591 ppm): an eclipsing binary at 94.4884 d?) |
| 44.40954 d | 9310 | 1.28 | 8.181 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 50, 2.9σ; another planet's transit or a gap's edge?)) |
| 47.94528 d | 9756 | 1.18 | 8.023 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 46, 2.6σ; another planet's transit or a gap's edge?)) |
| 42.41313 d | 9756 | 1.18 | 8.023 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 52, 2.6σ; another planet's transit or a gap's edge?)) |
| 36.15545 d | 9756 | 1.18 | 8.023 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 61, 2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.8σ (14801 and 5526 ppm): an eclipsing binary at 72.3109 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

