# K2-91

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 56520147 | 5 | 2 min, 3 min | 63,535 | 2459474 to 2461062 |
| K2 | ktwo211077024 | 1 | 29 min | 3,042 | 2457062 to 2457133 |

## K2-91 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| K2 | 39 | folded (SNR 20.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 50 transits folded at one period: T0 2457096.65978 ± 0.000879, P 1.4196029 ± 0.0000611 d, 1130 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-91 b subtracted; 63,268 points over 1587.67 d, white noise 6554 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 5.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.419656 d | 1279 | 1.07 | 7.2 | 65 | residue |
| 21.23116 d | 3299 | 1.56 | 6.895 | 6 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 36, 3.2σ; another planet's transit or a gap's edge?)) |
| 4.25888 d | 1588 | 1.55 | 6.374 | 21 | residue |
| 3.165039 d | 1118 | 1.9 | 5.956 | 30 | candidate (one transit deviates (epoch 246, 4.4σ; another planet's transit or a gap's edge?)) |
| 10.41584 d | 1926 | 2 | 5.712 | 9 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-91 b subtracted; 2,961 points over 70.7758 d, white noise 366.3 ppm; periods 0.5 to 35.388 d; the periodogram's noise floor is SNR 4.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.13856 d | 1811 | 3.1 | 12.87 | 3 | residue (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 3, -5.2σ; another planet's transit or a gap's edge?)) |
| 34.12333 d | 2143 | 3.19 | 11.44 | 2 | candidate (single event: one transit carries 63% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.0σ (1722 and 2910 ppm): an eclipsing binary at 68.2467 d?) |
| 18.78083 d | 1312 | 3 | 10.71 | 4 | residue (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 24.4) |
| 5.787675 d | 850.4 | 2.04 | 9.824 | 11 | alias (inconsistent depths: χ²/dof 12.2; odd/even depths differ by 7.5σ; odd/even depths differ by 7.7σ (161 and 1507 ppm): an eclipsing binary at 11.5754 d?) |
| 5.914216 d | 1056 | 2.04 | 9.663 | 7 | candidate (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 8.9) |

![Periodogram, K2](figures/residual_k2.svg)

