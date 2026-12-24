# HD 60779

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 65672998 | 3 | 2 min | 50,413 | 2458492 to 2460717 |

## HD 60779 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 2.99 | 0.02628 +0.00128 −0.00122 | 88.56 +0.03 −0.03 | 0.920 +0.008 −0.008 | 36.56 +0.68 −0.64 | 2.849 +0.092 −0.096 | 690 +69 −63 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![HD 60779 b folded, TESS](figures/HD_60779_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 60779 b subtracted; 50,220 points over 2225.31 d, white noise 224.6 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.3. Listed: 41.98549 d (212.6 ppm, SNR 9.495, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.98549 d | 212.6 | 1.93 | 9.495 | 3 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 53, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (348 and 155 ppm): an eclipsing binary at 83.9710 d?) |
| 42.7928 d | 283 | 1.35 | 9.061 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 38.36596 d | 283 | 1.35 | 9.061 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 25.87472 d | 283 | 1.35 | 9.061 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 25.00254 d | 283 | 1.35 | 9.059 | 2 | alias (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)
