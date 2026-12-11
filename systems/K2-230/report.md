# K2-230

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 288527728 | 1 | 2 min | 16,450 | 2459553 to 2459579 |
| K2 | ktwo228804845 | 1 | 29 min | 2,372 | 2457583 to 2457652 |

## K2-230 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| K2 | 19 | not recovered (fold SNR 4.93) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.93; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-230 b subtracted; 16,405 points over 25.2469 d, white noise 3832 ppm; periods 0.5 to 12.623 d; the periodogram's noise floor is SNR 2.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.497203 d | 1461 | 0.49 | 5.032 | 15 | candidate |
| 6.646661 d | 1946 | 0.973 | 4.869 | 4 | candidate |
| 0.6155412 d | 915.5 | 0.448 | 4.724 | 37 | candidate |
| 0.6538927 d | 757.9 | 0.665 | 4.635 | 35 | candidate |
| 1.376852 d | 1358 | 0.412 | 4.56 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-230 b subtracted; 2,287 points over 69.039 d, white noise 139.5 ppm; periods 0.5 to 28.648 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.33459 d | 2186 | 7.77 | 27.24 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 1, -14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.5σ; odd/even depths differ by 19.6σ (456 and 3581 ppm): an eclipsing binary at 50.6692 d?) |
| 23.92362 d | 2105 | 7.64 | 25.46 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -16.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.3σ; odd/even depths differ by 22.9σ (33 and 3590 ppm): an eclipsing binary at 47.8472 d?) |
| 17.39674 d | 2076 | 2.79 | 17.42 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 3, -11.8σ; another planet's transit or a gap's edge?)) |
| 25.62024 d | 3266 | 2.12 | 17.01 | 1 | residue (1 transit with data) |
| 15.94724 d | 1067 | 6.73 | 16.86 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 22.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.5σ; odd/even depths differ by 15.5σ (1859 and -83 ppm): an eclipsing binary at 31.8945 d?) |

![Periodogram, K2](figures/residual_k2.svg)

