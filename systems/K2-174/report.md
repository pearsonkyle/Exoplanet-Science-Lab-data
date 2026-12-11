# K2-174

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243014114 | 5 | 2 min, 3 min | 61,653 | 2459448 to 2461062 |
| K2 | ktwo210558622 | 1 | 29 min | 3,170 | 2457062 to 2457133 |

## K2-174 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 14.6 | 0.03741 +0.00139 −0.00130 | 89.89 +0.08 −0.12 | 0.075 +0.086 −0.054 | 39.35 +0.65 −0.67 | 3.921 +0.067 −0.072 | 1400 +106 −95 | ok, 5 windows |
| K2 | 4 | 4 | 2.69 | 0.03734 +0.00031 −0.00024 | 89.98 +0.01 −0.02 | 0.012 +0.011 −0.008 | 35.61 +0.02 −0.01 | 4.354 +0.002 −0.002 | 1395 +24 −18 | ok, not converged, 4 windows |

K2 fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**All missions on one line:** 9 times over 8.7 yr; T0 2457181.589296 ± 0.000930, P 19.56241202 ± 3.9e-5 d; χ²ᵣ 1.414, scatter 19.32 min (median error 8.93 min). No flag.

Period change (not significant): -14170 ± 7820 ms/yr (ΔBIC -2.444).

![O − C of K2-174 b](figures/K2-174_b_oc.svg)

![K2-174 b folded, TESS](figures/K2-174_b_tess_fold.svg)

![K2-174 b folded, K2](figures/K2-174_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-174 b subtracted; 61,421 points over 1614.14 d, white noise 2070 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.442636 d | 356.3 | 0.922 | 6.166 | 60 | candidate |
| 12.37033 d | 505.8 | 2.98 | 5.79 | 8 | candidate (single event: one transit carries 60% of the SNR²) |
| 22.38403 d | 561.4 | 3.64 | 5.639 | 6 | candidate (single event: one transit carries 76% of the SNR²; odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (1279 and 359 ppm): an eclipsing binary at 44.7681 d?) |
| 12.64286 d | 489.7 | 2.97 | 5.594 | 8 | candidate (single event: one transit carries 57% of the SNR²) |
| 14.14549 d | 1068 | 1.65 | 5.585 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-174 b subtracted; 3,116 points over 70.7144 d, white noise 74.62 ppm; periods 0.5 to 35.357 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.28101 d | 339.3 | 4.32 | 13.08 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.0σ (176 and 487 ppm): an eclipsing binary at 58.5620 d?) |
| 26.28831 d | 430.6 | 2.94 | 11.55 | 1 |  (1 transit with data; odd/even depths differ by 4.1σ (196 and 477 ppm): an eclipsing binary at 52.5766 d?) |
| 11.7931 d | 175.6 | 3.71 | 11.09 | 6 | candidate (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 29.0) |
| 17.11072 d | 222 | 2.98 | 10.83 | 5 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (125 and 286 ppm): an eclipsing binary at 34.2214 d?) |
| 11.67603 d | 134.8 | 5.24 | 10.27 | 7 | candidate (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 23.3; odd/even transits offset by 114.6 min (4.2σ): an eccentric eclipsing binary at 23.3521 d?) |

![Periodogram, K2](figures/residual_k2.svg)

