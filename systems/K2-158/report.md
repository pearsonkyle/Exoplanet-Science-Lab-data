# K2-158

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 35021200 | 2 | 2 min | 26,262 | 2459554 to 2460799 |
| K2 | ktwo201132684 | 1 | 29 min | 2,317 | 2457583 to 2457652 |

## K2-158 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.62) | — | — | — | — | — | — | — | not run |
| K2 | 5 | not recovered (fold SNR 3.82) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.62; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.82; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-158 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.53) | — | — | — | — | — | — | — | not run |
| K2 | 6 | not recovered (fold SNR 8.41) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.53; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 8.41; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-158 b, K2-158 c subtracted; 26,125 points over 1245.06 d, white noise 1878 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.58399 d | 713.7 | 10.8 | 8.568 | 2 | untested (single event: one transit carries 76% of the SNR²) |
| 24.10195 d | 713.7 | 10.8 | 8.568 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 23.63845 d | 713.7 | 10.8 | 8.568 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 23.19245 d | 713.7 | 10.8 | 8.568 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 22.76296 d | 713.7 | 10.8 | 8.568 | 2 | alias (single event: one transit carries 76% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-158 b, K2-158 c subtracted; 2,205 points over 69.0389 d, white noise 157.4 ppm; periods 0.5 to 31.031 d; the periodogram's noise floor is SNR 8.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.32324 d | 9429 | 2.8 | 21.71 | 1 |  (1 transit with data) |
| 16.85827 d | 12560 | 1.88 | 20.4 | 1 | alias (1 transit with data) |
| 18.6454 d | 8134 | 3.23 | 20.33 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.8σ; odd/even depths differ by 21.2σ (12241 and 507 ppm): an eclipsing binary at 37.2908 d?) |
| 27.02358 d | 6650 | 3.14 | 18.95 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.7σ; odd/even depths differ by 16.9σ (610 and 12306 ppm): an eclipsing binary at 54.0472 d?) |
| 16.4735 d | 6343 | 3.27 | 18.59 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, -12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.2σ; odd/even depths differ by 17.6σ (12153 and 194 ppm): an eclipsing binary at 32.9470 d?) |

![Periodogram, K2](figures/residual_k2.svg)

