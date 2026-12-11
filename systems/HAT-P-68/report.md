# HAT-P-68

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63189173 | 4 | 2 min | 61,189 | 2459500 to 2460286 |

## HAT-P-68 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | 38 | 1.03 | 0.15870 +0.00145 −0.00140 | 88.99 +0.58 −0.40 | 0.170 +0.064 −0.097 | 9.65 +0.08 −0.10 | 2.089 +0.011 −0.011 | 25186 +464 −442 | ok, 38 windows |

**All missions on one line:** 38 times over 2.1 yr; T0 2459887.133895 ± 0.000115, P 2.29840630 ± 7.4e-7 d; χ²ᵣ 0.73, scatter 0.8684 min (median error 1.03 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2.048 ± 1050 ms/yr (ΔBIC 3.638).

![O − C of HAT-P-68 b](figures/HAT-P-68_b_oc.svg)

![HAT-P-68 b folded, TESS](figures/HAT-P-68_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-68 b subtracted; 60,962 points over 785.085 d, white noise 5553 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 4.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.39124 d | 9709 | 0.806 | 10.32 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.3σ (13825 and 5638 ppm): an eclipsing binary at 86.7825 d?) |
| 41.74197 d | 10020 | 0.758 | 10.03 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 0, -3.3σ; another planet's transit or a gap's edge?)) |
| 44.19741 d | 11480 | 0.576 | 10.01 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.2σ (15522 and 6012 ppm): an eclipsing binary at 88.3948 d?) |
| 39.54506 d | 11480 | 0.576 | 10.01 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.2σ (15522 and 6012 ppm): an eclipsing binary at 79.0901 d?) |
| 45.80987 d | 10610 | 0.594 | 9.879 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (5648 and 15333 ppm): an eclipsing binary at 91.6197 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

