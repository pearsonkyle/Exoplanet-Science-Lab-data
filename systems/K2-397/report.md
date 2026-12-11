# K2-397

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 6139066 | 4 | 2 min | 63,111 | 2459474 to 2460259 |
| K2 | ktwo247383003 | 1 | 29 min | 3,352 | 2457822 to 2457901 |

## K2-397 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 5.13) | — | — | — | — | — | — | — | not run |
| K2 | 21 | folded (SNR 14.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.13; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 22 transits folded at one period: T0 2457862.87153 ± 0.000858, P 3.5721359 ± 0.000133 d, 471 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-397 b subtracted; 62,895 points over 785.255 d, white noise 2152 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.70971 d | 3637 | 2.12 | 11.45 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 4.1σ (4798 and 2277 ppm): an eclipsing binary at 111.4194 d?) |
| 48.28075 d | 3720 | 2.49 | 11.37 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 4.1σ (4878 and 2307 ppm): an eclipsing binary at 96.5615 d?) |
| 42.60053 d | 3760 | 2.52 | 11.36 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 4.1σ (4884 and 2308 ppm): an eclipsing binary at 85.2011 d?) |
| 51.72922 d | 3745 | 2.52 | 11.33 | 2 | alias (single event: one transit carries 83% of the SNR²) |
| 45.26306 d | 3745 | 2.52 | 11.33 | 2 | alias (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-397 b subtracted; 3,237 points over 79.5411 d, white noise 102.5 ppm; periods 0.5 to 39.771 d; the periodogram's noise floor is SNR 6.56. Listed: 27.28679 d (925.8 ppm, SNR 17.62, 3 transits); 28.89593 d (1304 ppm, SNR 16.74, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.81515 d | 2051 | 2.81 | 19.47 | 1 |  (1 transit with data; odd/even depths differ by 11.5σ (2028 and 211 ppm): an eclipsing binary at 61.6303 d?) |
| 37.87448 d | 1864 | 4.97 | 19.17 | 1 |  (1 transit with data) |
| 29.55216 d | 1438 | 3.27 | 19.04 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, -5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 6.9σ (1984 and 958 ppm): an eclipsing binary at 59.1043 d?) |
| 29.97664 d | 982.1 | 3.59 | 18.12 | 3 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 118.2; odd/even depths differ by 11.1σ; odd/even depths differ by 11.4σ (1936 and 581 ppm): an eclipsing binary at 59.9533 d?) |
| 27.28679 d | 925.8 | 4.46 | 17.62 | 3 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 2, -10.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.8σ; odd/even depths differ by 7.8σ (1490 and 634 ppm): an eclipsing binary at 54.5736 d?) |

![Periodogram, K2](figures/residual_k2.svg)

