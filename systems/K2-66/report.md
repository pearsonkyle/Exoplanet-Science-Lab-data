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

**TESS:** K2-66 b subtracted; 9,607 points over 22.9162 d, white noise 2640 ppm; periods 0.5 to 8.8697 d; the periodogram's noise floor is SNR 4.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.771263 d | 1988 | 6.06 | 12.14 | 4 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 3, -8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.7σ; odd/even depths differ by 10.4σ (210 and 3669 ppm): an eclipsing binary at 9.5425 d?) |
| 6.356146 d | 2280 | 5.15 | 12.09 | 3 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 2, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.6σ (5343 and 1763 ppm): an eclipsing binary at 12.7123 d?) |
| 3.786875 d | 1816 | 1.89 | 8.716 | 5 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 24.2) |
| 1.909054 d | 608.1 | 7.75 | 8.161 | 9 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 35.2; odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (157 and 995 ppm): an eclipsing binary at 3.8181 d?) |
| 2.387969 d | 697.9 | 7.73 | 8.083 | 7 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 46.1; odd/even depths differ by 10.4σ; odd/even depths differ by 9.2σ (1742 and 141 ppm): an eclipsing binary at 4.7759 d?) |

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

