# K2-148

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 423358488 | 2 | 2 min | 24,990 | 2459448 to 2459498 |
| K2 | ktwo220194974 | 1 | 29 min | 3,234 | 2457392 to 2457471 |

## K2-148 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3) | — | — | — | — | — | — | — | not run |
| K2 | 15 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-148 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| K2 | 10 | not recovered (fold SNR 4.23) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.23; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-148 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| K2 | 8 | not recovered (fold SNR 4.89) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.89; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-148 b, K2-148 c, K2-148 d subtracted; 24,890 points over 50.6335 d, white noise 4395 ppm; periods 0.5 to 25.317 d; the periodogram's noise floor is SNR 3.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.00699 d | 25730 | 11.1 | 13.32 | 1 |  (1 transit with data; odd/even depths differ by 11.8σ (26337 and -1313 ppm): an eclipsing binary at 26.0140 d?) |
| 13.88417 d | 27460 | 10.4 | 13.22 | 2 | alias (single event: one transit carries 100% of the SNR²; odd/even depths differ by 13.0σ (26394 and 219 ppm): an eclipsing binary at 27.7683 d?) |
| 12.66984 d | 15630 | 1.79 | 11.95 | 1 |  (1 transit with data) |
| 25.33638 d | 15000 | 1.6 | 11.93 | 1 |  (1 transit with data) |
| 9.896159 d | 5259 | 0.498 | 8.468 | 5 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 5, 7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (8783 and 2894 ppm): an eclipsing binary at 19.7923 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-148 b, K2-148 c, K2-148 d subtracted; 3,106 points over 77.9878 d, white noise 403.5 ppm; periods 0.5 to 38.994 d; the periodogram's noise floor is SNR 11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.93679 d | 16600 | 1.18 | 44.65 | 1 | alias (1 transit with data) |
| 20.31333 d | 17910 | 2.35 | 39.42 | 1 | alias (1 transit with data) |
| 29.88492 d | 17920 | 2.19 | 39.28 | 1 | threshold (1 transit with data; odd/even depths differ by 24.5σ (110 and 17728 ppm): an eclipsing binary at 59.7698 d?) |
| 33.02861 d | 17690 | 2.08 | 39.19 | 1 | alias (1 transit with data) |
| 31.10585 d | 17070 | 1.87 | 39.17 | 1 | alias (1 transit with data; odd/even depths differ by 22.2σ (645 and 17974 ppm): an eclipsing binary at 62.2117 d?) |

![Periodogram, K2](figures/residual_k2.svg)

