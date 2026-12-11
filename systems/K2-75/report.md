# K2-75

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 250996363 | 3 | 2 min | 38,953 | 2459448 to 2460829 |
| K2 | ktwo206348688 | 1 | 29 min | 2,936 | 2456977 to 2457046 |

## K2-75 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| K2 | 9 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-75 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 27.7 | 0.02896 +0.00258 −0.00238 | 88.73 +0.76 −0.66 | 0.446 +0.181 −0.262 | 20.00 +1.75 −1.79 | 6.386 +0.513 −0.500 | 839 +156 −132 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-75 c folded, K2](figures/K2-75_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-75 b, K2-75 c subtracted; 38,760 points over 1380.77 d, white noise 3542 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 5.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.02628 d | 2335 | 5.05 | 8.994 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 50, 3.8σ; another planet's transit or a gap's edge?)) |
| 31.29359 d | 2335 | 5.05 | 8.994 | 2 | residue (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 43, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (3784 and 1099 ppm): an eclipsing binary at 62.5872 d?) |
| 28.31325 d | 2335 | 5.05 | 8.994 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 47, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (3784 and 1099 ppm): an eclipsing binary at 56.6265 d?) |
| 22.86839 d | 2335 | 5.05 | 8.994 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 59, 3.8σ; another planet's transit or a gap's edge?)) |
| 34.97519 d | 2335 | 5.05 | 8.994 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 38, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (1099 and 3784 ppm): an eclipsing binary at 69.9504 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-75 b, K2-75 c subtracted; 2,843 points over 69.0185 d, white noise 131.5 ppm; periods 0.5 to 34.509 d; the periodogram's noise floor is SNR 2.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.82268 d | 2106 | 5.04 | 6.816 | 1 |  (1 transit with data) |
| 19.88822 d | 851.7 | 7.15 | 6.658 | 4 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 11.3; odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (41 and 1475 ppm): an eclipsing binary at 39.7764 d?) |
| 27.27304 d | 1309 | 6.73 | 6.639 | 2 | alias (single event: one transit carries 96% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (1773 and 468 ppm): an eclipsing binary at 54.5461 d?) |
| 17.9119 d | 795.5 | 6.9 | 5.912 | 4 | residue (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 2, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.1σ (89 and 1424 ppm): an eclipsing binary at 35.8238 d?) |
| 13.26995 d | 644 | 7.38 | 5.603 | 5 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 11.1) |

![Periodogram, K2](figures/residual_k2.svg)

