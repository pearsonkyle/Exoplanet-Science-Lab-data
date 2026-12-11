# HD 80653

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 55315929 | 4 | 2 min, 3 min | 42,755 | 2459526 to 2461063 |
| K2 | ktwo251279430 | 1 | 29 min | 3,498 | 2458096 to 2458175 |

## HD 80653 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 96 | folded (SNR 14.4) | — | 0.01264 +0.00051 −0.00048 | 82.49 +3.47 −2.19 | 0.391 +0.096 −0.179 | 2.97 +0.10 −0.10 | 1.766 +0.078 −0.050 | 160 +13 −12 | ok, 96 windows |
| K2 | 108 | folded (SNR 22.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit; all 107 transits folded at one period: T0 2460294.60275 ± 0.00156, P 0.7195803 ± 0.00000254 d, 158 ppm in the fold.

K2: too shallow to time transit by transit; all 111 transits folded at one period: T0 2458135.14202 ± 0.00117, P 0.7195386 ± 0.0000366 d, 159 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 80653 b folded, TESS](figures/HD_80653_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 80653 b subtracted; 42,595 points over 1536.48 d, white noise 641.4 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 5.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.910624 d | 281.4 | 0.622 | 6.455 | 16 | candidate |
| 6.903329 d | 198.6 | 1.56 | 5.894 | 11 | candidate |
| 5.88991 d | 191.3 | 1.6 | 5.773 | 11 | candidate |
| 1.391095 d | 77.28 | 2.17 | 5.678 | 48 | candidate |
| 22.71532 d | 139.9 | 10.7 | 5.622 | 4 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HD 80653 b subtracted; 3,399 points over 79.4532 d, white noise 49.26 ppm; periods 0.5 to 39.727 d; the periodogram's noise floor is SNR 8.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.38716 d | 1874 | 3.51 | 41.52 | 1 | residue (1 transit with data; odd/even depths differ by 14.5σ (771 and 1878 ppm): an eclipsing binary at 76.7743 d?) |
| 39.12332 d | 2020 | 2.35 | 40.35 | 1 | residue (1 transit with data; odd/even depths differ by 24.9σ (31 and 2023 ppm): an eclipsing binary at 78.2466 d?) |
| 37.4278 d | 1510 | 2.88 | 36.94 | 1 | residue (1 transit with data; odd/even depths differ by 25.1σ (93 and 1963 ppm): an eclipsing binary at 74.8556 d?) |
| 34.28016 d | 1675 | 2.36 | 36.59 | 1 | residue (1 transit with data; odd/even depths differ by 27.3σ (9 and 2020 ppm): an eclipsing binary at 68.5603 d?) |
| 36.85657 d | 1206 | 2.98 | 35.85 | 2 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 1, -16.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.7σ; odd/even depths differ by 23.3σ (402 and 1945 ppm): an eclipsing binary at 73.7131 d?) |

![Periodogram, K2](figures/residual_k2.svg)

