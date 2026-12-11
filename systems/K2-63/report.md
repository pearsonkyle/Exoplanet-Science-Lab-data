# K2-63

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 437699592 | 2 | 2 min | 25,549 | 2459448 to 2460828 |
| K2 | ktwo206101302 | 1 | 29 min | 3,097 | 2456977 to 2457046 |

## K2-63 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 2 | 8.66 | 0.01990 +0.00145 −0.00115 | 88.42 +1.04 −1.04 | 0.646 +0.173 −0.368 | 23.66 +5.79 −5.68 | 5.179 +0.220 −0.199 | 396 +60 −44 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-63 b folded, K2](figures/K2-63_b_k2_fold.svg)

## K2-63 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| K2 | 2 | 2 | 4.96 | 0.03232 +0.00249 −0.00226 | 88.20 +0.63 −0.69 | 0.901 +0.043 −0.096 | 28.67 +10.86 −7.08 | 3.428 +0.448 −0.281 | 1045 +167 −141 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![K2-63 c folded, K2](figures/K2-63_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-63 b, K2-63 c subtracted; 25,430 points over 1380.5 d, white noise 4139 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 8.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.41632 d | 9658 | 4.08 | 18.88 | 1 |  (1 transit with data) |
| 21.02728 d | 5265 | 4.21 | 15.47 | 2 | unstable (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.5σ; odd/even depths differ by 10.9σ (1886 and 9517 ppm): an eclipsing binary at 42.0546 d?) |
| 16.45638 d | 4961 | 4.21 | 14.8 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.2σ; odd/even depths differ by 12.2σ (1285 and 9517 ppm): an eclipsing binary at 32.9128 d?) |
| 24.4897 d | 4953 | 4.21 | 14.58 | 2 | unstable (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 9.1σ; another planet's transit or a gap's edge?)) |
| 23.64523 d | 4953 | 4.21 | 14.58 | 2 | unstable (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 9.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-63 b, K2-63 c subtracted; 3,036 points over 69.0796 d, white noise 112.3 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 7.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.47941 d | 1458 | 2.54 | 28.2 | 3 | unstable (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 174.3; odd/even depths differ by 15.5σ; odd/even depths differ by 15.9σ (759 and 2419 ppm): an eclipsing binary at 36.9588 d?) |
| 27.6926 d | 1170 | 4.43 | 27.65 | 3 | unstable (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 180.2; odd/even depths differ by 17.7σ; odd/even depths differ by 18.5σ (88 and 1682 ppm): an eclipsing binary at 55.3852 d?) |
| 28.06109 d | 1133 | 3.75 | 25.59 | 3 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 228.4; odd/even depths differ by 19.4σ; odd/even depths differ by 19.7σ (10 and 1764 ppm): an eclipsing binary at 56.1222 d?) |
| 17.51743 d | 1408 | 1.79 | 22.05 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -14.3σ; another planet's transit or a gap's edge?)) |
| 13.83877 d | 583.5 | 5.25 | 20.5 | 5 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 174.1; odd/even depths differ by 17.7σ; odd/even depths differ by 17.7σ (39 and 1044 ppm): an eclipsing binary at 27.6775 d?) |

![Periodogram, K2](figures/residual_k2.svg)

