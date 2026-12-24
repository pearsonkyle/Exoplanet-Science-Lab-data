# K2-73

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38354061 | 2 | 2 min | 25,937 | 2459448 to 2460829 |
| K2 | ktwo206245553 | 1 | 29 min | 3,098 | 2456977 to 2457046 |

## K2-73 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.29) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 9 | 3.83 | 0.02332 +0.00045 −0.00045 | 88.66 +0.56 −0.40 | 0.364 +0.090 −0.144 | 15.53 +0.61 −0.61 | 3.535 +0.056 −0.056 | 544 +21 −21 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.29; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 0.2 yr; T0 2457010.159203 ± 0.001480, P 7.49600328 ± 7.3e-4 d; χ²ᵣ 2.985, scatter 11.63 min (median error 3.83 min). No flag.

![O − C of K2-73 b](figures/K2-73_b_oc.svg)

![K2-73 b folded, K2](figures/K2-73_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-73 b subtracted; 25,818 points over 1380.8 d, white noise 2155 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.0669 d | 2111 | 1.49 | 9.117 | 4 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 2, 5.8σ; another planet's transit or a gap's edge?)) |
| 10.45712 d | 1784 | 1.51 | 8.726 | 4 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 2, 6.3σ; another planet's transit or a gap's edge?)) |
| 6.728145 d | 2190 | 1.31 | 8.636 | 3 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.1σ (4722 and 996 ppm): an eclipsing binary at 13.4563 d?) |
| 9.411528 d | 1975 | 1.58 | 8.409 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 2, 6.2σ; another planet's transit or a gap's edge?)) |
| 5.09502 d | 1274 | 1.52 | 8.198 | 7 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 4, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (728 and 1695 ppm): an eclipsing binary at 10.1900 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-73 b subtracted; 3,033 points over 69.0797 d, white noise 66.96 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 5.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.97697 d | 945.7 | 2.85 | 22.37 | 1 |  (1 transit with data) |
| 32.15206 d | 812.3 | 2.51 | 20.23 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.5σ (970 and 69 ppm): an eclipsing binary at 64.3041 d?) |
| 32.78561 d | 809.8 | 2.52 | 20.23 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ) |
| 26.10184 d | 466.5 | 2.96 | 17.45 | 2 | residue (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, -11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.3σ; odd/even depths differ by 13.8σ (60 and 864 ppm): an eclipsing binary at 52.2037 d?) |
| 19.10052 d | 490.9 | 2.81 | 16.77 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -10.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.8σ; odd/even depths differ by 15.1σ (43 and 948 ppm): an eclipsing binary at 38.2010 d?) |

![Periodogram, K2](figures/residual_k2.svg)
