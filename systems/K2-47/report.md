# K2-47

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301603728 | 3 | 2 min | 47,295 | 2459527 to 2460285 |
| K2 | ktwo201647718 | 1 | 29 min | 3,397 | 2456810 to 2456890 |

## K2-47 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 5.01) | — | — | — | — | — | — | — | not run |
| K2 | 3 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.01; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-47 b subtracted; 47,136 points over 758.934 d, white noise 7723 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.333267 d | 3182 | 1.33 | 6.171 | 7 | candidate |
| 13.38479 d | 2805 | 3.92 | 6.02 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 3.333324 d | 2400 | 0.727 | 5.766 | 19 | candidate |
| 41.43038 d | 4290 | 1.33 | 5.544 | 3 | alias |
| 6.554652 d | 2215 | 1.82 | 5.485 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-47 b subtracted; 3,319 points over 79.9292 d, white noise 438.1 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.1375 d | 3094 | 0.791 | 9.241 | 0 |  (0 transits with data) |
| 13.69336 d | 2585 | 0.84 | 8.905 | 0 |  (0 transits with data) |
| 27.87747 d | 2748 | 1.36 | 8.261 | 1 |  (1 transit with data) |
| 32.22873 d | 1311 | 3.22 | 8.187 | 3 | residue (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 1, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ) |
| 31.30665 d | 2054 | 1.41 | 8.139 | 2 | residue (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 1, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (627 and 2998 ppm): an eclipsing binary at 62.6133 d?) |

![Periodogram, K2](figures/residual_k2.svg)

