# HATS-26

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 315002523 | 6 | 2 min | 91,595 | 2458518 to 2461073 |

## HATS-26 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | 40 | 3.48 | 0.08695 +0.00116 −0.00117 | 85.98 +2.23 −1.50 | 0.355 +0.109 −0.189 | 5.07 +0.24 −0.24 | 5.162 +0.049 −0.040 | 7560 +203 −203 | ok, 40 windows |

**All missions on one line:** 40 times over 7.0 yr; T0 2459809.856689 ± 0.000394, P 3.30239572 ± 1.3e-6 d; χ²ᵣ 1.062, scatter 4.006 min (median error 3.48 min). No flag.

No period stands out in the O − C.

Period change (not significant): 187 ± 136 ms/yr (ΔBIC 1.679).

![O − C of HATS-26 b](figures/HATS-26_b_oc.svg)

![HATS-26 b folded, TESS](figures/HATS-26_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-26 b subtracted; 91,232 points over 2554.89 d, white noise 4118 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.63873 d | 2962 | 9.56 | 12.65 | 3 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, -3.4σ; another planet's transit or a gap's edge?)) |
| 65.04691 d | 2888 | 10.4 | 12.55 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (3878 and 1726 ppm): an eclipsing binary at 130.0938 d?) |
| 79.27592 d | 2887 | 10.4 | 12.55 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, -3.6σ; another planet's transit or a gap's edge?)) |
| 74.61263 d | 2887 | 10.4 | 12.55 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, -3.6σ; another planet's transit or a gap's edge?)) |
| 35.72937 d | 2464 | 11.1 | 12.44 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 71, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (2965 and 1665 ppm): an eclipsing binary at 71.4587 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

