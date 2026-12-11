# K2-6

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo201384232 | 1 | 29 min | 3,327 | 2456810 to 2456890 |

## K2-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 2 | 2 | 8.12 | 0.02442 +0.00129 −0.00115 | 89.50 +0.33 −0.32 | 0.375 +0.188 −0.243 | 43.21 +3.29 −4.18 | 5.170 +0.228 −0.202 | 596 +65 −55 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

![K2-6 b folded, K2](figures/K2-6_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-6 b subtracted; 3,225 points over 79.8681 d, white noise 149 ppm; periods 0.5 to 39.934 d; the periodogram's noise floor is SNR 3.65. Listed: 39.54466 d (934.4 ppm, SNR 11.76, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 39.54466 d | 934.4 | 4.35 | 11.76 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 19.77923 d | 541.8 | 4.39 | 9.285 | 4 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 3, -5.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 6.8σ (165 and 934 ppm): an eclipsing binary at 39.5585 d?) |
| 23.8082 d | 536.1 | 3.96 | 9.086 | 4 | candidate (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 16.7) |
| 19.15493 d | 948.7 | 1.51 | 8.528 | 1 |  (1 transit with data) |
| 7.91172 d | 592.6 | 0.878 | 8.177 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

