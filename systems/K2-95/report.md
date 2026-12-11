# K2-95

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 195193025 | 1 | 2 min | 14,632 | 2460262 to 2460286 |
| K2 | ktwo211916756 | 2 | 29 min, 59 s | 76,110 | 2457140 to 2458302 |

## K2-95 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| K2 | 13 | folded (SNR 26.9) | — | 0.07589 +0.00182 −0.00174 | 89.83 +0.11 −0.16 | 0.105 +0.103 −0.072 | 35.43 +0.95 −0.88 | 2.327 +0.064 −0.062 | 5759 +279 −261 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 13 transits folded at one period: T0 2457718.42630 ± 0.00154, P 10.1348075 ± 0.0000466 d, 6930 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-95 b folded, K2](figures/K2-95_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-95 b subtracted; 14,562 points over 23.3563 d, white noise 33380 ppm; periods 0.5 to 11.678 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7687218 d | 20150 | 0.143 | 5.133 | 27 | candidate |
| 6.003427 d | 11210 | 3.49 | 5.112 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 7.785083 d | 15340 | 2.98 | 5.071 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 8.298701 d | 28990 | 0.552 | 4.841 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 4.558913 d | 23980 | 0.588 | 4.763 | 4 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-95 b subtracted; 75,802 points over 1162.73 d, white noise 3529 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 9.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.37468 d | 14050 | 5.19 | 31.12 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 17, 28.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.9σ; odd/even depths differ by 35.0σ (36228 and 2807 ppm): an eclipsing binary at 134.7494 d?) |
| 76.35797 d | 14050 | 5.19 | 31.12 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 15, 28.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.9σ; odd/even depths differ by 35.0σ (36220 and 2807 ppm): an eclipsing binary at 152.7159 d?) |
| 81.81153 d | 14670 | 4.78 | 31.09 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 28.2σ; another planet's transit or a gap's edge?)) |
| 71.58509 d | 14670 | 4.78 | 31.09 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 16, 28.2σ; another planet's transit or a gap's edge?)) |
| 63.62931 d | 13380 | 4.78 | 29.07 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, 29.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.4σ (426 and 13799 ppm): an eclipsing binary at 127.2586 d?) |

![Periodogram, K2](figures/residual_k2.svg)

