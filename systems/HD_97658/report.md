# HD 97658

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 82308728 | 2 | 2 min | 29,388 | 2458900 to 2459664 |

## HD 97658 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 1.71 | 0.02785 +0.00039 −0.00047 | 89.16 +0.22 −0.21 | 0.368 +0.073 −0.089 | 24.81 +0.81 −0.83 | 2.825 +0.023 −0.019 | 776 +22 −26 | ok, 4 windows |

**All missions on one line:** 4 times over 2.1 yr; T0 2459445.830842 ± 0.000443, P 9.48930579 ± 1.3e-5 d; χ²ᵣ 0.5611, scatter 1.552 min (median error 1.71 min). No flag.

![O − C of HD 97658 b](figures/HD_97658_b_oc.svg)

![HD 97658 b folded, TESS](figures/HD_97658_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 97658 b subtracted; 29,257 points over 764.13 d, white noise 311.9 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.842601 d | 289.7 | 0.436 | 6.16 | 6 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 96, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (154 and 446 ppm): an eclipsing binary at 15.6852 d?) |
| 12.74739 d | 333.5 | 0.471 | 6.031 | 4 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 59, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.8σ (571 and 145 ppm): an eclipsing binary at 25.4948 d?) |
| 8.611408 d | 194.7 | 1.83 | 5.992 | 4 | unstable (odd/even depths differ by 3.1σ; odd/even depths differ by 3.4σ (533 and 158 ppm): an eclipsing binary at 17.2228 d?) |
| 12.02111 d | 227.5 | 1.49 | 5.976 | 3 | candidate |
| 5.853272 d | 262.9 | 0.364 | 5.878 | 8 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 129, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |

![Periodogram, TESS](figures/residual_tess.svg)

