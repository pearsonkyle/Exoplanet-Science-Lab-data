# HAT-P-25

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 35022727 | 6 | 30 min, 2 min | 76,234 | 2458791 to 2460259 |

## HAT-P-25 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | 36 | 1.28 | 0.12825 +0.00110 −0.00123 | 87.82 +0.34 −0.29 | 0.406 +0.045 −0.055 | 10.47 +0.23 −0.22 | 2.874 +0.019 −0.018 | 16449 +285 −315 | ok, not converged, 36 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 36 times over 4.0 yr; T0 2459713.649070 ± 0.000159, P 3.65281684 ± 1.3e-6 d; χ²ᵣ 1.076, scatter 1.455 min (median error 1.28 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2.581 ± 176 ms/yr (ΔBIC 3.583).

![O − C of HAT-P-25 b](figures/HAT-P-25_b_oc.svg)

![HAT-P-25 b folded, TESS](figures/HAT-P-25_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-25 b subtracted; 75,952 points over 1468.63 d, white noise 3617 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.50827 d | 3149 | 4.96 | 11.51 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, -3.3σ; another planet's transit or a gap's edge?)) |
| 50.67843 d | 3177 | 3.85 | 11.21 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 13, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (4889 and 1829 ppm): an eclipsing binary at 101.3569 d?) |
| 54.29832 d | 3177 | 3.85 | 11.21 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 12, 3.9σ; another planet's transit or a gap's edge?)) |
| 58.47511 d | 3177 | 3.85 | 11.21 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 11, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (4889 and 1829 ppm): an eclipsing binary at 116.9502 d?) |
| 63.34804 d | 3177 | 3.85 | 11.21 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 10, 3.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

