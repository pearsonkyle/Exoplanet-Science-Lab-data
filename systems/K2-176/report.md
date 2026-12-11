# K2-176

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 440724456 | 5 | 2 min | 74,816 | 2459448 to 2460259 |
| K2 | ktwo210667381 | 1 | 29 min | 3,202 | 2457062 to 2457133 |

## K2-176 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| K2 | 13 | folded (SNR 10.7) | — | 0.01501 +0.00078 −0.00081 | 89.14 +0.60 −0.74 | 0.220 +0.179 −0.154 | 14.45 +0.45 −0.43 | 2.754 +0.135 −0.136 | 225 +24 −24 | ok, 12 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 13 transits folded at one period: T0 2457098.75784 ± 0.00262, P 5.3295754 ± 0.000684 d, 239 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-176 b folded, K2](figures/K2-176_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-176 b subtracted; 74,545 points over 811.678 d, white noise 3481 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.98254 d | 1913 | 1.2 | 7.075 | 6 | alias (single event: one transit carries 60% of the SNR²; odd/even depths differ by 3.7σ; odd/even depths differ by 3.8σ (1225 and 3395 ppm): an eclipsing binary at 29.9651 d?) |
| 16.94576 d | 1208 | 2.43 | 7.048 | 7 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 3, 3.6σ; another planet's transit or a gap's edge?)) |
| 32.41225 d | 1752 | 1.78 | 6.581 | 4 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 2, 3.7σ; another planet's transit or a gap's edge?)) |
| 13.86904 d | 1600 | 3.55 | 6.484 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 12.83986 d | 1416 | 1.75 | 6.295 | 6 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 5, 4.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-176 b subtracted; 3,155 points over 70.7347 d, white noise 104.8 ppm; periods 0.5 to 35.367 d; the periodogram's noise floor is SNR 9.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.592575 d | 67010 | 0.263 | 27.76 | 0 | alias (0 transits with data) |
| 0.6130313 d | 37600 | 0.245 | 27.06 | 0 | alias (0 transits with data) |
| 0.7151708 d | 80670 | 0.233 | 25.89 | 0 | alias (0 transits with data) |
| 0.8786352 d | 72490 | 0.212 | 25.39 | 0 | alias (0 transits with data) |
| 0.8377356 d | 52800000000 | 0.379 | 25.37 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

