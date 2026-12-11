# K2-279

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 709015 | 1 | 2 min | 10,211 | 2460775 to 2460799 |
| K2 | ktwo212782836 | 2 | 29 min, 59 s | 99,987 | 2457218 to 2458247 |

## K2-279 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| K2 | 20 | folded (SNR 13.4) | — | 0.01193 +0.00045 −0.00050 | 88.50 +0.32 −0.23 | 0.439 +0.063 −0.086 | 16.77 +0.31 −0.29 | 2.963 +0.099 −0.100 | 142 +11 −12 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 21 transits folded at one period: T0 2457735.06952 ± 0.0026, P 7.1242805 ± 0.0000623 d, 128 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-279 b folded, K2](figures/K2-279_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-279 b subtracted; 10,121 points over 23.69 d, white noise 1957 ppm; periods 0.5 to 9.3281 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7269661 d | 801.5 | 0.353 | 5.582 | 21 | candidate |
| 3.933504 d | 1356 | 0.566 | 5.327 | 4 | candidate |
| 1.452662 d | 562.1 | 1.23 | 5.12 | 10 | candidate |
| 7.678762 d | 578.2 | 3.62 | 4.98 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 2.842337 d | 1095 | 0.678 | 4.895 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-279 b subtracted; 99,650 points over 1028.6 d, white noise 171.8 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.6689 d | 678 | 1.56 | 16.02 | 2 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 11, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.6σ (458 and 945 ppm): an eclipsing binary at 169.3378 d?) |
| 71.64292 d | 677.7 | 1.56 | 16.02 | 2 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 13, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.6σ (458 and 947 ppm): an eclipsing binary at 143.2858 d?) |
| 62.09053 d | 677.4 | 1.56 | 16.02 | 2 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 15, -3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.6σ (458 and 945 ppm): an eclipsing binary at 124.1811 d?) |
| 93.13579 d | 675.9 | 1.56 | 16.01 | 2 | untested (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 10, -3.6σ; another planet's transit or a gap's edge?)) |
| 77.61316 d | 675.9 | 1.56 | 16.01 | 2 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 12, -3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

