# K2-249

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 176910179 | 3 | 2 min | 40,706 | 2459282 to 2460798 |
| K2 | ktwo228748383 | 1 | 29 min | 2,353 | 2457583 to 2457652 |

## K2-249 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 5.74) | — | — | — | — | — | — | — | not run |
| K2 | 5 | not recovered (fold SNR 5.5) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.74; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.5; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-249 b subtracted; 40,542 points over 1516.36 d, white noise 3035 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.86658 d | 1609 | 3.77 | 6.757 | 2 | untested (single event: one transit carries 71% of the SNR²) |
| 42.27628 d | 1608 | 3.77 | 6.753 | 2 | untested (single event: one transit carries 70% of the SNR²) |
| 4.736046 d | 1861 | 0.455 | 6.544 | 11 | candidate |
| 11.11853 d | 891.1 | 2.67 | 5.603 | 6 | candidate (single event: one transit carries 61% of the SNR²) |
| 1.174212 d | 507.6 | 1 | 5.52 | 48 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-249 b subtracted; 2,281 points over 69.039 d, white noise 188.7 ppm; periods 0.5 to 28.648 d; the periodogram's noise floor is SNR 10. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.75325 d | 5447 | 5.49 | 40.3 | 1 | threshold (1 transit with data; odd/even depths differ by 19.3σ (135 and 6104 ppm): an eclipsing binary at 49.5065 d?) |
| 26.73523 d | 4889 | 4.58 | 36.4 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -17.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 21.1σ (48 and 6486 ppm): an eclipsing binary at 53.4705 d?) |
| 25.3308 d | 3212 | 7.44 | 34.29 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -21.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.7σ; odd/even depths differ by 28.1σ (210 and 5572 ppm): an eclipsing binary at 50.6616 d?) |
| 23.91275 d | 3581 | 6.45 | 34.25 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -21.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.1σ; odd/even depths differ by 28.0σ (-21 and 5795 ppm): an eclipsing binary at 47.8255 d?) |
| 23.19209 d | 2750 | 6.39 | 29.8 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 22.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.7σ; odd/even depths differ by 21.2σ (54 and 3810 ppm): an eclipsing binary at 46.3842 d?) |

![Periodogram, K2](figures/residual_k2.svg)

