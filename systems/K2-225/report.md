# K2-225

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98677125 | 4 | 30 min, 2 min | 41,078 | 2458572 to 2460798 |
| K2 | ktwo228734900 | 1 | 29 min | 2,371 | 2457583 to 2457652 |

## K2-225 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 7.14) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 8.14 | 0.02195 +0.00088 −0.00085 | 88.48 +0.57 −0.40 | 0.494 +0.093 −0.167 | 18.07 +1.21 −1.10 | 6.345 +0.208 −0.193 | 482 +39 −37 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.14; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.2 yr; T0 2457619.106802 ± 0.003400, P 15.86887392 ± 2.1e-3 d; χ²ᵣ 0.03571, scatter 0.9287 min (median error 8.14 min). No flag.

![O − C of K2-225 b](figures/K2-225_b_oc.svg)

![K2-225 b folded, K2](figures/K2-225_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-225 b subtracted; 40,911 points over 2226.11 d, white noise 1927 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.02746 d | 1715 | 5.99 | 11 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 41.19575 d | 1701 | 6.01 | 10.99 | 2 | alias (single event: one transit carries 87% of the SNR²) |
| 37.07618 d | 1701 | 6.01 | 10.99 | 2 | alias (single event: one transit carries 87% of the SNR²) |
| 46.34522 d | 1701 | 6.01 | 10.99 | 2 | alias (single event: one transit carries 87% of the SNR²) |
| 40.08331 d | 1851 | 5.08 | 10.67 | 2 | alias (single event: one transit carries 85% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-225 b subtracted; 2,283 points over 69.039 d, white noise 95.09 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 9.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.92592 d | 1503 | 6.63 | 33.65 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -20.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.9σ; odd/even depths differ by 26.0σ (30 and 2390 ppm): an eclipsing binary at 47.8518 d?) |
| 23.41446 d | 1147 | 8.43 | 32.63 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -22.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.4σ; odd/even depths differ by 31.0σ (26 and 2139 ppm): an eclipsing binary at 46.8289 d?) |
| 14.01417 d | 737.3 | 7.7 | 28.28 | 4 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 412.8; odd/even depths differ by 17.4σ; odd/even depths differ by 17.4σ (1181 and 276 ppm): an eclipsing binary at 28.0283 d?) |
| 16.60705 d | 1343 | 4.99 | 27.45 | 3 | unstable (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 19.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.4σ; odd/even depths differ by 23.8σ (2448 and -3 ppm): an eclipsing binary at 33.2141 d?) |
| 13.32085 d | 696.7 | 8.55 | 26.24 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 30.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.4σ; odd/even depths differ by 23.6σ (1315 and 69 ppm): an eclipsing binary at 26.6417 d?) |

![Periodogram, K2](figures/residual_k2.svg)

