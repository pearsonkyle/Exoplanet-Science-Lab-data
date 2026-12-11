# K2-375

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175290532 | 4 | 2 min | 62,056 | 2459500 to 2460286 |
| K2 | ktwo212006318 | 2 | 29 min | 5,487 | 2457140 to 2458302 |

## K2-375 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.47) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 8.86) | — | 0.01532 +0.00153 −0.00122 | 88.34 +1.01 −0.99 | 0.512 +0.216 −0.304 | 17.18 +1.87 −2.22 | 5.593 +0.630 −0.742 | 235 +49 −36 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.47; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 10 transits folded at one period: T0 2457725.24058 ± 0.00703, P 14.4474542 ± 0.000302 d, 251 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-375 b folded, K2](figures/K2-375_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-375 b subtracted; 61,852 points over 785.185 d, white noise 4903 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.08142 d | 2686 | 4.14 | 7.432 | 2 | candidate (single event: one transit carries 83% of the SNR²) |
| 44.86391 d | 2756 | 3.79 | 7.386 | 2 | alias (single event: one transit carries 83% of the SNR²) |
| 20.06189 d | 1499 | 3.72 | 6.195 | 5 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 2, 4.1σ; another planet's transit or a gap's edge?)) |
| 11.11032 d | 1317 | 3.27 | 6.123 | 7 | alias (single event: one transit carries 73% of the SNR²) |
| 27.7764 d | 1670 | 3.52 | 6.073 | 4 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 2, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-375 b subtracted; 5,356 points over 1162.34 d, white noise 129.1 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 5.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.40116 d | 817.3 | 7.98 | 16.73 | 2 | untested (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?)) |
| 71.30775 d | 817.3 | 7.98 | 16.73 | 2 | untested (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (1046 and 541 ppm): an eclipsing binary at 142.6155 d?) |
| 66.85101 d | 817.3 | 7.98 | 16.73 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?)) |
| 62.9186 d | 817.3 | 7.98 | 16.73 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (1046 and 541 ppm): an eclipsing binary at 125.8372 d?) |
| 59.42312 d | 817.3 | 7.98 | 16.73 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

