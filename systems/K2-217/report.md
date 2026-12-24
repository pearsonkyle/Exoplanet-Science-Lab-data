# K2-217

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405333767 | 3 | 2 min | 39,051 | 2459448 to 2460233 |
| K2 | ktwo220487418 | 1 | 29 min | 3,311 | 2457392 to 2457471 |

## K2-217 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| K2 | 6 | folded (SNR 7.2) | — | 0.01690 +0.00110 −0.00114 | 89.39 +0.42 −0.59 | 0.160 +0.145 −0.111 | 14.74 +1.64 −1.25 | 7.281 +0.728 −0.761 | 286 +38 −37 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 6 transits folded at one period: T0 2457437.05770 ± 0.00988, P 14.1511384 ± 0.00619 d, 277 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-217 b folded, K2](figures/K2-217_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-217 b subtracted; 38,895 points over 785.285 d, white noise 2588 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.28642 d | 1932 | 1.78 | 8.174 | 3 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.2σ (4093 and 953 ppm): an eclipsing binary at 34.5728 d?) |
| 12.33582 d | 1700 | 1.47 | 7.709 | 4 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 1, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 8.382884 d | 1243 | 1.81 | 7.648 | 6 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 2, 6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (724 and 2432 ppm): an eclipsing binary at 16.7658 d?) |
| 18.50811 d | 1711 | 1.83 | 7.365 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.7σ (4060 and 719 ppm): an eclipsing binary at 37.0162 d?) |
| 6.556819 d | 1217 | 2.59 | 7.304 | 4 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 2, 5.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-217 b subtracted; 3,204 points over 78.233 d, white noise 107.3 ppm; periods 0.5 to 39.116 d; the periodogram's noise floor is SNR 5.39. Listed: 33.10201 d (1366 ppm, SNR 23.24, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.10201 d | 1366 | 5.45 | 23.24 | 3 | threshold (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 2, -12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 7.9σ (2060 and 1066 ppm): an eclipsing binary at 66.2040 d?) |
| 36.51843 d | 1303 | 5.44 | 18.71 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 1, -6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 8.2σ (651 and 1795 ppm): an eclipsing binary at 73.0369 d?) |
| 16.53991 d | 818.9 | 5.1 | 17.86 | 5 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 114.8; odd/even depths differ by 15.1σ; odd/even depths differ by 14.0σ (81 and 1372 ppm): an eclipsing binary at 33.0798 d?) |
| 30.43581 d | 1066 | 4.69 | 16.16 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.7σ (483 and 1205 ppm): an eclipsing binary at 60.8716 d?) |
| 8.270964 d | 534.7 | 5.15 | 15.64 | 9 | alias (inconsistent depths: χ²/dof 71.5; odd/even depths differ by 9.2σ; odd/even depths differ by 8.2σ (249 and 817 ppm): an eclipsing binary at 16.5419 d?; odd/even transits offset by 95.9 min (5.5σ): an eccentric eclipsing binary at 16.5419 d?) |

![Periodogram, K2](figures/residual_k2.svg)
