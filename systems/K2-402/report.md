# K2-402

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 393548451 | 3 | 2 min | 46,033 | 2459527 to 2460286 |
| K2 | ktwo248621597 | 1 | 29 min | 3,573 | 2457906 to 2457985 |

## K2-402 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 7.63 | 0.02172 +0.00094 −0.00087 | 88.63 +0.64 −0.67 | 0.547 +0.152 −0.222 | 22.75 +2.76 −3.18 | 5.021 +0.153 −0.158 | 472 +42 −37 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.1 yr; T0 2457937.695930 ± 0.002740, P 17.27307471 ± 2.8e-3 d; χ²ᵣ 0.7901, scatter 6.475 min (median error 7.63 min). No flag.

![O − C of K2-402 b](figures/K2-402_b_oc.svg)

![K2-402 b folded, K2](figures/K2-402_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-402 b subtracted; 45,875 points over 758.841 d, white noise 4490 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.77626 d | 3401 | 0.618 | 6.405 | 5 | candidate (single event: one transit carries 53% of the SNR²) |
| 6.813964 d | 2507 | 0.552 | 6.088 | 9 | candidate (single event: one transit carries 51% of the SNR²) |
| 13.5413 d | 1825 | 1.52 | 5.848 | 6 | candidate |
| 9.451321 d | 1851 | 1.36 | 5.693 | 6 | candidate |
| 14.16238 d | 1354 | 10.4 | 5.663 | 3 | candidate (one transit deviates (epoch 1, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.4σ (8113 and 1200 ppm): an eclipsing binary at 28.3248 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-402 b subtracted; 3,518 points over 79.5617 d, white noise 116.8 ppm; periods 0.5 to 39.781 d; the periodogram's noise floor is SNR 3.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.21733 d | 528.4 | 1.99 | 11.23 | 3 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 1, -5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 6.9σ (30 and 745 ppm): an eclipsing binary at 66.4347 d?) |
| 27.22792 d | 617.1 | 2.35 | 10.84 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ) |
| 22.14116 d | 403.9 | 1.81 | 9.71 | 4 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 27.8) |
| 34.09674 d | 479 | 2.27 | 9.499 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 6.3σ (54 and 728 ppm): an eclipsing binary at 68.1935 d?) |
| 22.72814 d | 425.6 | 1.98 | 9.463 | 3 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.0σ (250 and 611 ppm): an eclipsing binary at 45.4563 d?) |

![Periodogram, K2](figures/residual_k2.svg)

