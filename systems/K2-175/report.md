# K2-175

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 435279748 | 5 | 2 min | 74,823 | 2459448 to 2460259 |
| K2 | ktwo210643811 | 1 | 29 min | 3,233 | 2457062 to 2457133 |

## K2-175 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.92) | — | — | — | — | — | — | — | not run |
| K2 | 8 | 6 | 17.5 | 0.01395 +0.00055 −0.00056 | 88.78 +0.83 −1.02 | 0.284 +0.203 −0.193 | 13.15 +0.97 −1.03 | 5.310 +0.339 −0.326 | 195 +16 −15 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.92; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 6 times over 0.2 yr; T0 2457101.843162 ± 0.009490, P 9.53061493 ± 4.3e-3 d; χ²ᵣ 3.851, scatter 38.04 min (median error 17.5 min). No flag.

![O − C of K2-175 b](figures/K2-175_b_oc.svg)

![K2-175 b folded, K2](figures/K2-175_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-175 b subtracted; 74,537 points over 811.685 d, white noise 1156 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.55574 d | 656.6 | 1.56 | 6.572 | 4 | candidate |
| 0.6841616 d | 157.9 | 0.523 | 5.858 | 154 | candidate |
| 1.509379 d | 141.4 | 1.24 | 5.313 | 68 | candidate |
| 5.310612 d | 264.2 | 1.29 | 5.259 | 19 | candidate |
| 4.097548 d | 262.2 | 0.925 | 5.224 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-175 b subtracted; 3,203 points over 70.6937 d, white noise 66.23 ppm; periods 0.5 to 35.347 d; the periodogram's noise floor is SNR 3.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.98218 d | 445.6 | 1.87 | 11.99 | 2 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, -4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (178 and 680 ppm): an eclipsing binary at 67.9644 d?) |
| 33.64451 d | 315.4 | 2.19 | 11.2 | 3 | residue (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 42.7; odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (28 and 464 ppm): an eclipsing binary at 67.2890 d?) |
| 29.00601 d | 334.7 | 1.75 | 10.79 | 3 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 2, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (60 and 463 ppm): an eclipsing binary at 58.0120 d?) |
| 25.98128 d | 321 | 1.85 | 10.44 | 3 | residue (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 2, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (172 and 400 ppm): an eclipsing binary at 51.9626 d?) |
| 22.41713 d | 277.5 | 2.08 | 9.905 | 3 | residue (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 3, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ (371 and 140 ppm): an eclipsing binary at 44.8343 d?) |

![Periodogram, K2](figures/residual_k2.svg)

