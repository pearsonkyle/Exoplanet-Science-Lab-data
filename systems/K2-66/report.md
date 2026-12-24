# K2-66

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 50183101 | 1 | 2 min | 9,653 | 2459448 to 2459471 |
| K2 | ktwo206153219 | 1 | 29 min | 2,891 | 2456977 to 2457046 |

## K2-66 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.57) | — | — | — | — | — | — | — | not run |
| K2 | 12 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.57; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-66 b subtracted; 9,610 points over 22.919 d, white noise 2639 ppm; periods 0.5 to 8.8706 d; the periodogram's noise floor is SNR 4.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.349583 d | 2240 | 5.15 | 12.23 | 3 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 2, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 6.7σ (5342 and 1748 ppm): an eclipsing binary at 12.6992 d?) |
| 4.769821 d | 1972 | 6.08 | 12.2 | 4 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 3, -8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.8σ; odd/even depths differ by 10.4σ (209 and 3642 ppm): an eclipsing binary at 9.5396 d?) |
| 3.819723 d | 1105 | 6.5 | 9.494 | 5 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 50.4; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (1588 and 769 ppm): an eclipsing binary at 7.6394 d?) |
| 2.104192 d | 1306 | 2.06 | 7.954 | 7 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 20.0) |
| 4.066698 d | 1128 | 6.12 | 7.946 | 3 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (279 and 1589 ppm): an eclipsing binary at 8.1334 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-66 b subtracted; 2,770 points over 69.0796 d, white noise 129.5 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.90164 d | 926.7 | 5.58 | 8.055 | 4 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 15.0; odd/even depths differ by 6.7σ; odd/even depths differ by 7.0σ (120 and 1691 ppm): an eclipsing binary at 37.8033 d?) |
| 25.829 d | 1685 | 2.77 | 7.99 | 2 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 1, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 5.0σ (312 and 2293 ppm): an eclipsing binary at 51.6580 d?) |
| 19.60412 d | 1212 | 3 | 7.512 | 4 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 1, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (185 and 2129 ppm): an eclipsing binary at 39.2082 d?) |
| 13.26773 d | 998.5 | 3.4 | 6.959 | 4 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 16.8) |
| 13.06565 d | 806.4 | 3.12 | 6.668 | 6 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 10.2) |

![Periodogram, K2](figures/residual_k2.svg)
