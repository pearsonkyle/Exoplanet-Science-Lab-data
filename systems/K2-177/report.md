# K2-177

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 114031109 | 5 | 2 min | 74,058 | 2459448 to 2460259 |
| K2 | ktwo210857328 | 1 | 29 min | 3,051 | 2457062 to 2457133 |

## K2-177 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| K2 | 5 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-177 b subtracted; 73,786 points over 811.658 d, white noise 2909 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.39261 d | 765.4 | 2.46 | 6.187 | 10 | candidate |
| 9.123166 d | 1234 | 0.768 | 5.993 | 11 | candidate |
| 1.351058 d | 587.7 | 0.451 | 5.776 | 77 | candidate |
| 0.6538664 d | 277.6 | 0.993 | 5.753 | 157 | candidate |
| 7.187895 d | 890.3 | 0.997 | 5.718 | 15 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-177 b subtracted; 2,819 points over 70.7755 d, white noise 116.6 ppm; periods 0.5 to 35.388 d; the periodogram's noise floor is SNR 12.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.09008 d | 4727 | 4.24 | 59.11 | 1 | alias (1 transit with data; odd/even depths differ by 22.8σ (493 and 4733 ppm): an eclipsing binary at 64.1802 d?) |
| 25.75079 d | 4580 | 4.42 | 58.29 | 1 | threshold (1 transit with data) |
| 21.05633 d | 2350 | 4.88 | 50.95 | 3 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 839.2; odd/even depths differ by 39.0σ; odd/even depths differ by 36.5σ (73 and 3665 ppm): an eclipsing binary at 42.1127 d?) |
| 24.53106 d | 4981 | 2.36 | 48.93 | 1 | alias (1 transit with data) |
| 14.04336 d | 2092 | 4.66 | 47.77 | 5 | residue (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 479.7) |

![Periodogram, K2](figures/residual_k2.svg)
