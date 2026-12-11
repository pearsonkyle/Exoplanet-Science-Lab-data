# K2-227

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 156599123 | 1 | 2 min | 16,291 | 2459553 to 2459579 |
| K2 | ktwo228760097 | 1 | 29 min | 2,314 | 2457583 to 2457652 |

## K2-227 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.62) | — | — | — | — | — | — | — | not run |
| K2 | 4 | folded (SNR 24.1) | — | 0.02587 +0.00031 −0.00059 | 89.10 +0.38 −0.29 | 0.434 +0.127 −0.183 | 27.47 +1.18 −1.22 | 3.520 +0.244 −0.222 | 669 +16 −30 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.62; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 5 transits folded at one period: T0 2457619.29010 ± 0.00152, P 13.6803855 ± 0.00104 d, 3150 ppm in the fold.

K2 fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

![K2-227 b folded, K2](figures/K2-227_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-227 b subtracted; 16,247 points over 25.1732 d, white noise 1922 ppm; periods 0.5 to 12.587 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.502813 d | 886.1 | 1.07 | 5.516 | 6 | alias |
| 1.738768 d | 792.8 | 0.584 | 5.38 | 13 | candidate |
| 3.600629 d | 944.6 | 0.809 | 5.115 | 6 | candidate |
| 5.213967 d | 1155 | 0.776 | 4.999 | 4 | alias |
| 4.920342 d | 851.8 | 1.4 | 4.961 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-227 b subtracted; 2,214 points over 69.039 d, white noise 90.37 ppm; periods 0.5 to 27.895 d; the periodogram's noise floor is SNR 7.43. Listed: 24.83297 d (2253 ppm, SNR 34.58, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.83297 d | 2253 | 5.17 | 34.58 | 2 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 1, -5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 7.1σ (1523 and 2491 ppm): an eclipsing binary at 49.6659 d?) |
| 15.48585 d | 1647 | 3.4 | 22.23 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 9.8σ (1909 and 8 ppm): an eclipsing binary at 30.9717 d?) |
| 13.0318 d | 1469 | 3.61 | 20.94 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 3, -13.8σ; another planet's transit or a gap's edge?)) |
| 22.46244 d | 1377 | 3.5 | 20.62 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -13.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.2σ; odd/even depths differ by 16.5σ (189 and 2375 ppm): an eclipsing binary at 44.9249 d?) |
| 12.39912 d | 1009 | 3.48 | 19.56 | 4 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 185.2; odd/even depths differ by 22.1σ; odd/even depths differ by 21.8σ (2246 and -10 ppm): an eclipsing binary at 24.7982 d?) |

![Periodogram, K2](figures/residual_k2.svg)

