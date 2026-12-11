# K2-169

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 12770870 | 2 | 2 min | 25,985 | 2459448 to 2460829 |
| K2 | ktwo206007892 | 1 | 29 min | 3,034 | 2456978 to 2457046 |

## K2-169 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| K2 | 11 | folded (SNR 7.45) | — | 0.00979 +0.00074 −0.00074 | 88.88 +0.72 −0.62 | 0.310 +0.161 −0.196 | 15.77 +0.63 −0.64 | 2.949 +0.147 −0.164 | 96 +15 −14 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 11 transits folded at one period: T0 2457013.91410 ± 0.00421, P 6.3803580 ± 0.00136 d, 100 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-169 b folded, K2](figures/K2-169_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-169 b subtracted; 25,868 points over 1380.78 d, white noise 2428 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.252172 d | 774 | 0.604 | 6.255 | 28 | candidate |
| 1.019946 d | 789.7 | 0.424 | 5.973 | 35 | candidate |
| 2.425549 d | 1061 | 0.579 | 5.936 | 14 | candidate |
| 0.5999782 d | 371 | 1.12 | 5.922 | 61 | candidate |
| 2.538429 d | 850.8 | 0.901 | 5.913 | 14 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-169 b subtracted; 2,967 points over 68.6506 d, white noise 69.82 ppm; periods 0.5 to 34.325 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.61633 d | 363 | 4.79 | 15.42 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 5.1σ (182 and 463 ppm): an eclipsing binary at 59.2327 d?) |
| 22.00824 d | 269.2 | 4.38 | 14.54 | 4 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 9.6σ (89 and 438 ppm): an eclipsing binary at 44.0165 d?) |
| 10.99923 d | 224.4 | 3.44 | 13.04 | 7 | candidate (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 30.7; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (70 and 297 ppm): an eclipsing binary at 21.9985 d?) |
| 28.09328 d | 459.1 | 2.11 | 11.29 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 2.002927 d | 75.91 | 4.16 | 11.12 | 33 | candidate (inconsistent depths: χ²/dof 8.9; odd/even depths differ by 3.2σ (56 and 99 ppm): an eclipsing binary at 4.0059 d?) |

![Periodogram, K2](figures/residual_k2.svg)

