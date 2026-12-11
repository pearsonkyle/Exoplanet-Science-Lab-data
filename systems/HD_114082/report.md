# HD 114082

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441546821 | 6 | 2 min | 105,665 | 2459334 to 2461125 |

## HD 114082 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 1.08 | 0.06764 +0.00032 −0.00037 | 89.78 +0.02 −0.02 | 0.445 +0.033 −0.036 | 114.73 +2.17 −2.11 | 14.574 +0.060 −0.064 | 4575 +44 −49 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![HD 114082 b folded, TESS](figures/HD_114082_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 114082 b subtracted; 105,189 points over 1791.57 d, white noise 363.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.45776 d | 3471 | 9.55 | 34.19 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 238.9; odd/even depths differ by 9.2σ; odd/even depths differ by 11.1σ (3739 and 254 ppm): an eclipsing binary at 66.9155 d?) |
| 67.64285 d | 2691 | 10.4 | 32.25 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 25, -19.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.1σ; odd/even depths differ by 26.1σ (378 and 4734 ppm): an eclipsing binary at 135.2857 d?) |
| 78.04944 d | 2691 | 10.4 | 32.25 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 22, -19.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.1σ; odd/even depths differ by 26.1σ (4735 and 378 ppm): an eclipsing binary at 156.0989 d?) |
| 34.98819 d | 2693 | 10.4 | 32.25 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 49, -19.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.0σ; odd/even depths differ by 26.1σ (379 and 4738 ppm): an eclipsing binary at 69.9764 d?) |
| 84.55356 d | 2690 | 10.4 | 32.25 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 20, -19.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

