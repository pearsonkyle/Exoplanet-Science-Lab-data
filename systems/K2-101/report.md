# K2-101

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175265494 | 2 | 2 min, 3 min | 16,130 | 2460262 to 2461062 |
| K2 | ktwo211913977 | 3 | 29 min, 59 s | 189,737 | 2457140 to 2458302 |

## K2-101 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.09) | — | — | — | — | — | — | — | not run |
| K2 | 13 | folded (SNR 9.61) | — | 0.02359 +0.00138 −0.00142 | 89.03 +0.18 −0.15 | 0.530 +0.075 −0.096 | 31.09 +0.56 −0.49 | 3.165 +0.169 −0.170 | 557 +67 −65 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.09; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 16 transits folded at one period: T0 2457725.08018 ± 0.00129, P 14.6760510 ± 0.0000563 d, 616 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-101 b folded, K2](figures/K2-101_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-101 b subtracted; 16,028 points over 800.012 d, white noise 3288 ppm; periods 0.5 to 15.997 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.688399 d | 1677 | 0.533 | 5.485 | 13 | candidate |
| 3.941711 d | 2098 | 0.679 | 5.28 | 6 | candidate |
| 6.039857 d | 1958 | 1.25 | 5.268 | 4 | candidate |
| 9.829646 d | 2286 | 1.15 | 5.161 | 3 | alias |
| 2.703547 d | 1840 | 0.558 | 5.106 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-101 b subtracted; 189,063 points over 1162.73 d, white noise 116.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.99253 d | 4209 | 2.14 | 19 | 2 | residue (single event: one transit carries 100% of the SNR²; odd/even depths differ by 9.2σ (4346 and 93 ppm): an eclipsing binary at 85.9851 d?) |
| 70.44018 d | 2935 | 1.96 | 17.94 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ; odd/even depths differ by 9.7σ (3747 and 629 ppm): an eclipsing binary at 140.8804 d?) |
| 41.97089 d | 3390 | 2.12 | 17.81 | 2 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 26, -5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 11.7σ (4347 and 775 ppm): an eclipsing binary at 83.9418 d?) |
| 57.32902 d | 3277 | 1.99 | 17.39 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.1σ; odd/even depths differ by 9.8σ (4469 and 599 ppm): an eclipsing binary at 114.6580 d?) |
| 60.49379 d | 2798 | 2 | 17.27 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.4σ; odd/even depths differ by 10.2σ (218 and 3695 ppm): an eclipsing binary at 120.9876 d?) |

![Periodogram, K2](figures/residual_k2.svg)

