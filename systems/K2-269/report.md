# K2-269

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 21339280 | 5 | 2 min, 3 min | 64,423 | 2459500 to 2461063 |
| K2 | ktwo211491383 | 3 | 29 min, 59 s | 117,267 | 2457140 to 2458302 |

## K2-269 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| K2 | 49 | folded (SNR 12.2) | — | 0.01008 +0.00007 −0.00004 | 89.29 +0.51 −1.37 | 0.085 +0.180 −0.061 | 7.13 +0.49 −0.72 | 4.463 +0.538 −0.341 | 102 +1 −1 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 52 transits folded at one period: T0 2457721.84249 ± 0.00267, P 4.1446380 ± 0.0000329 d, 77.1 ppm in the fold.

K2 fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

![K2-269 b folded, K2](figures/K2-269_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-269 b subtracted; 64,187 points over 1562.1 d, white noise 1740 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 23.4. Listed: 56.69733 d (6176 ppm, SNR 32.94, 2 transits); 41.38347 d (2990 ppm, SNR 24.04, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.69733 d | 6176 | 14.7 | 32.94 | 2 | candidate (single event: one transit carries 98% of the SNR²; odd/even depths differ by 22.7σ (6196 and -201 ppm): an eclipsing binary at 113.3947 d?) |
| 55.68713 d | 3323 | 4.92 | 26.3 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 27, 14.5σ; another planet's transit or a gap's edge?)) |
| 41.38347 d | 2990 | 4.92 | 24.04 | 2 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 37, 16.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 21.8σ; odd/even depths differ by 21.8σ (6083 and 592 ppm): an eclipsing binary at 82.7669 d?) |
| 51.87127 d | 3064 | 4.54 | 23.3 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 29, 16.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.1σ; odd/even depths differ by 22.1σ (6243 and 416 ppm): an eclipsing binary at 103.7425 d?) |
| 58.45378 d | 2844 | 4.54 | 22.43 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 26, 17.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-269 b subtracted; 116,521 points over 1162.69 d, white noise 60.45 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 29.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.93507 d | 6839 | 3.43 | 173.2 | 1 | threshold (1 transit with data) |
| 53.04517 d | 7943 | 1.94 | 166.4 | 1 | alias (1 transit with data) |
| 56.25313 d | 7656 | 1.98 | 163.1 | 1 |  (1 transit with data) |
| 76.60015 d | 3957 | 3.14 | 135.8 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -84.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 108.5σ; odd/even depths differ by 113.9σ (7180 and 67 ppm): an eclipsing binary at 153.2003 d?) |
| 75.61626 d | 3787 | 3.15 | 130.7 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -84.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 108.9σ; odd/even depths differ by 98.9σ (5927 and 54 ppm): an eclipsing binary at 151.2325 d?) |

![Periodogram, K2](figures/residual_k2.svg)

