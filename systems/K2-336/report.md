# K2-336

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 46382728 | 4 | 2 min, 3 min | 49,846 | 2459500 to 2461063 |
| K2 | ktwo211763214 | 3 | 29 min | 9,071 | 2457140 to 2458302 |

## K2-336 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.98) | — | — | — | — | — | — | — | not run |
| K2 | 10 | folded (SNR 14.6) | — | 0.01385 +0.00065 −0.00057 | 89.61 +0.26 −0.27 | 0.259 +0.183 −0.173 | 38.24 +0.79 −0.70 | 4.118 +0.172 −0.259 | 192 +18 −15 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.98; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 12 transits folded at one period: T0 2457718.84336 ± 0.00363, P 21.1946226 ± 0.000229 d, 208 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-336 b folded, K2](figures/K2-336_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-336 b subtracted; 49,665 points over 1562.58 d, white noise 3290 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.30058 d | 10970 | 8.25 | 26.73 | 1 |  (1 transit with data; odd/even depths differ by 9.9σ (10998 and 2378 ppm): an eclipsing binary at 78.6012 d?) |
| 40.33481 d | 11080 | 8.25 | 26.72 | 1 |  (1 transit with data) |
| 45.71489 d | 7079 | 2.33 | 20.75 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -11.1σ; another planet's transit or a gap's edge?)) |
| 46.25473 d | 6492 | 2.33 | 19.89 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 33, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.6σ; odd/even depths differ by 16.7σ (12370 and 1388 ppm): an eclipsing binary at 92.5095 d?) |
| 44.67043 d | 6835 | 2.14 | 19.79 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 34, 11.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-336 b subtracted; 8,900 points over 1162.69 d, white noise 90 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.52792 d | 2112 | 4.36 | 21.89 | 1 | threshold (1 transit with data; odd/even depths differ by 19.3σ (2160 and 3 ppm): an eclipsing binary at 177.0558 d?) |
| 86.78058 d | 1829 | 4.16 | 19.47 | 1 |  (1 transit with data) |
| 55.78607 d | 944.5 | 2.3 | 18.12 | 2 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 20, 8.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 10.1σ (684 and 1998 ppm): an eclipsing binary at 111.5721 d?; odd/even transits offset by 38.4 min (17.4σ): an eccentric eclipsing binary at 111.5721 d?) |
| 67.00383 d | 933.6 | 1.83 | 18.1 | 2 | threshold (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 16, 9.3σ; another planet's transit or a gap's edge?)) |
| 71.863 d | 2206 | 1.73 | 16.32 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

