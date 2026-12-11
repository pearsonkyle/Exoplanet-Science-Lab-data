# K2-351

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 187273748 | 1 | 2 min | 11,412 | 2460775 to 2460799 |
| K2 | ktwo212543933 | 1 | 29 min | 3,447 | 2457217 to 2457296 |

## K2-351 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| K2 | 10 | 9 | 8.09 | 0.02724 +0.00091 −0.00090 | 87.70 +0.39 −0.35 | 0.643 +0.061 −0.079 | 16.02 +1.08 −0.91 | 2.983 +0.098 −0.094 | 742 +50 −48 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 0.2 yr; T0 2457246.918486 ± 0.006650, P 7.81012321 ± 2.8e-3 d; χ²ᵣ 12.69, scatter 39.26 min (median error 8.09 min). Flags: excess scatter.

![O − C of K2-351 b](figures/K2-351_b_oc.svg)

![K2-351 b folded, K2](figures/K2-351_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-351 b subtracted; 11,336 points over 23.6624 d, white noise 10710 ppm; periods 0.5 to 10.5 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.364612 d | 6912 | 0.26 | 5.604 | 12 | candidate |
| 2.382361 d | 7667 | 0.348 | 5.438 | 7 | candidate |
| 1.169083 d | 6530 | 0.256 | 5.436 | 13 | candidate |
| 6.150709 d | 10880 | 0.516 | 5.017 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 0.8044645 d | 2427 | 0.968 | 4.749 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-351 b subtracted; 3,372 points over 78.826 d, white noise 189.9 ppm; periods 0.5 to 39.413 d; the periodogram's noise floor is SNR 3.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.28646 d | 663.9 | 5.8 | 14.04 | 3 | alias (single event: one transit carries 89% of the SNR²; inconsistent depths: χ²/dof 53.8; odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (67 and 886 ppm): an eclipsing binary at 54.5729 d?) |
| 21.23989 d | 476.7 | 5.73 | 12.34 | 4 | alias (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 53.5; odd/even depths differ by 10.5σ; odd/even depths differ by 10.5σ (58 and 873 ppm): an eclipsing binary at 42.4798 d?) |
| 23.30292 d | 600.3 | 4.67 | 11.23 | 4 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 7.1σ (140 and 872 ppm): an eclipsing binary at 46.6058 d?) |
| 14.15684 d | 264.5 | 9.85 | 11.05 | 6 | alias (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 46.7; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (189 and 351 ppm): an eclipsing binary at 28.3137 d?) |
| 10.64194 d | 288.4 | 4.76 | 9.317 | 8 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 28.7; odd/even depths differ by 7.2σ; odd/even depths differ by 7.2σ (66 and 511 ppm): an eclipsing binary at 21.2839 d?) |

![Periodogram, K2](figures/residual_k2.svg)

