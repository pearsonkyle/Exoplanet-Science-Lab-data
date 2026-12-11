# HAT-P-31

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 320798691 | 5 | 2 min | 73,662 | 2459010 to 2460506 |

## HAT-P-31 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 1.88 | 0.08684 +0.00058 −0.00060 | 86.46 +0.23 −0.18 | 0.664 +0.019 −0.026 | 8.62 +0.23 −0.18 | 4.938 +0.031 −0.038 | 7540 +100 −103 | ok, not converged, 22 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 22 times over 4.1 yr; T0 2459726.580528 ± 0.000437, P 5.00526595 ± 3.9e-6 d; χ²ᵣ 2.36, scatter 5.58 min (median error 1.88 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -465.5 ± 615 ms/yr (ΔBIC 1.74).

![O − C of HAT-P-31 b](figures/HAT-P-31_b_oc.svg)

![HAT-P-31 b folded, TESS](figures/HAT-P-31_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-31 b subtracted; 73,330 points over 1496.03 d, white noise 1821 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 5.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.5355 d | 1168 | 6.64 | 8.1 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 34.03076 d | 1323 | 6.65 | 8.05 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 37.52712 d | 671.6 | 7.83 | 7.5 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 43.04465 d | 701.6 | 5.55 | 7.442 | 4 | alias (single event: one transit carries 65% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (407 and 1019 ppm): an eclipsing binary at 86.0893 d?) |
| 29.27069 d | 646.2 | 6.12 | 7.206 | 4 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.6σ (333 and 972 ppm): an eclipsing binary at 58.5414 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

