# K2-218

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 266014458 | 2 | 2 min | 28,620 | 2459474 to 2460233 |
| K2 | ktwo220503236 | 1 | 29 min | 3,229 | 2457392 to 2457471 |

## K2-218 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 4.75) | — | — | — | — | — | — | — | not run |
| K2 | 9 | folded (SNR 7.29) | — | 0.01899 +0.00129 −0.00129 | 89.45 +0.38 −0.53 | 0.163 +0.154 −0.109 | 16.93 +0.82 −0.84 | 3.907 +0.195 −0.187 | 360 +51 −47 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.75; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 9 transits folded at one period: T0 2457431.19618 ± 0.00367, P 8.6771120 ± 0.00141 d, 498 ppm in the fold.

K2 fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

![K2-218 b folded, K2](figures/K2-218_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-218 b subtracted; 28,499 points over 758.632 d, white noise 3675 ppm; periods 0.5 to 28.188 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.62504 d | 1799 | 2.39 | 6.334 | 3 | candidate |
| 3.694294 d | 1765 | 0.642 | 6.22 | 11 | candidate |
| 6.014952 d | 1727 | 1.1 | 6.152 | 7 | candidate (one transit deviates (epoch 4, 3.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (835 and 3163 ppm): an eclipsing binary at 12.0299 d?) |
| 0.593365 d | 536.5 | 1.03 | 5.796 | 67 | candidate |
| 0.9535241 d | 895.1 | 0.594 | 5.777 | 40 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-218 b subtracted; 3,105 points over 78.2534 d, white noise 163.5 ppm; periods 0.5 to 39.127 d; the periodogram's noise floor is SNR 33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.30937 d | 11990 | 5.14 | 145.3 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -93.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 121.5σ; odd/even depths differ by 137.7σ (20493 and 104 ppm): an eclipsing binary at 58.6187 d?) |
| 38.46697 d | 11130 | 5.54 | 142.7 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -95.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 122.0σ; odd/even depths differ by 121.3σ (20204 and -22 ppm): an eclipsing binary at 76.9339 d?) |
| 20.19061 d | 10880 | 5.34 | 140.9 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -96.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 131.4σ; odd/even depths differ by 131.8σ (20336 and 56 ppm): an eclipsing binary at 40.3812 d?) |
| 27.30624 d | 11770 | 4.9 | 140.8 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 82.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 124.7σ; odd/even depths differ by 147.0σ (20964 and 16 ppm): an eclipsing binary at 54.6125 d?) |
| 36.17365 d | 9980 | 5.57 | 135.9 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 98.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 138.0σ; odd/even depths differ by 147.5σ (20188 and 37 ppm): an eclipsing binary at 72.3473 d?) |

![Periodogram, K2](figures/residual_k2.svg)

