# HAT-P-40

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 199671901 | 7 | 30 min, 2 min | 100,211 | 2458739 to 2460610 |

## HAT-P-40 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | 34 | 1.89 | 0.07936 +0.00056 −0.00053 | 87.42 +1.42 −0.99 | 0.266 +0.090 −0.143 | 5.89 +0.16 −0.17 | 6.088 +0.028 −0.025 | 6298 +89 −84 | ok, not converged, 34 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 34 times over 5.1 yr; T0 2460150.048379 ± 0.000223, P 4.45721379 ± 1.9e-6 d; χ²ᵣ 0.9347, scatter 1.676 min (median error 1.89 min). No flag.

No period stands out in the O − C.

Period change (not significant): 16.06 ± 194 ms/yr (ΔBIC 3.52).

![O − C of HAT-P-40 b](figures/HAT-P-40_b_oc.svg)

![HAT-P-40 b folded, TESS](figures/HAT-P-40_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-40 b subtracted; 99,672 points over 1871.62 d, white noise 1836 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.54. Listed: 82.28739 d (2597 ppm, SNR 23.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.28739 d | 2597 | 8.62 | 23.68 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 22, -11.1σ; another planet's transit or a gap's edge?)) |
| 77.9014 d | 2864 | 7.94 | 23.51 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.1σ; odd/even depths differ by 15.1σ (4355 and 587 ppm): an eclipsing binary at 155.8028 d?) |
| 49.57362 d | 3003 | 6.75 | 22.96 | 4 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 79.5; odd/even depths differ by 14.7σ; odd/even depths differ by 14.5σ (4550 and 670 ppm): an eclipsing binary at 99.1472 d?) |
| 79.87927 d | 2506 | 7.94 | 22.49 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 13, -11.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.8σ; odd/even depths differ by 16.8σ (616 and 4354 ppm): an eclipsing binary at 159.7585 d?) |
| 66.93144 d | 2164 | 7.95 | 22.44 | 3 | threshold (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 176.6; odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (1610 and 2440 ppm): an eclipsing binary at 133.8629 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
