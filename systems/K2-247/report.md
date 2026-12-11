# K2-247

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 110999033 | 2 | 2 min | 24,691 | 2459554 to 2460798 |
| K2 | ktwo228725791 | 1 | 29 min | 2,349 | 2457583 to 2457652 |

## K2-247 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| K2 | 22 | folded (SNR 11.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 31 transits folded at one period: T0 2457616.73406 ± 0.0018, P 2.2504137 ± 0.000203 d, 955 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-247 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.44) | — | — | — | — | — | — | — | not run |
| K2 | 7 | folded (SNR 7.31) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.44; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 10 transits folded at one period: T0 2457614.10833 ± 0.00312, P 6.4945523 ± 0.00102 d, 1110 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-247 b, K2-247 c subtracted; 24,568 points over 1243.57 d, white noise 9084 ppm; periods 0.5 to 23.862 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.781068 d | 6960 | 0.773 | 6.418 | 4 | unstable (single event: one transit carries 52% of the SNR²) |
| 7.871094 d | 4014 | 2.17 | 6.322 | 4 | alias (single event: one transit carries 66% of the SNR²) |
| 0.9048728 d | 2008 | 0.896 | 6.062 | 37 | alias |
| 3.656942 d | 5047 | 0.581 | 6.013 | 9 | candidate |
| 5.038002 d | 3097 | 2.04 | 5.646 | 6 | candidate (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-247 b, K2-247 c subtracted; 2,266 points over 69.039 d, white noise 385.7 ppm; periods 0.5 to 28.648 d; the periodogram's noise floor is SNR 7.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.7361 d | 9303 | 3 | 28.46 | 1 |  (1 transit with data) |
| 23.92222 d | 6291 | 4.34 | 26.57 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.5σ; odd/even depths differ by 15.1σ (396 and 9122 ppm): an eclipsing binary at 47.8444 d?) |
| 12.50918 d | 9183 | 1.75 | 23.7 | 1 |  (1 transit with data) |
| 15.45238 d | 9889 | 1.25 | 22.68 | 1 | alias (1 transit with data) |
| 13.00379 d | 5010 | 3.84 | 22.56 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 3, -15.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ (5022 and 220 ppm): an eclipsing binary at 26.0076 d?) |

![Periodogram, K2](figures/residual_k2.svg)

