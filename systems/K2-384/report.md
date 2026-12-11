# K2-384

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399702475 | 6 | 30 min, 2 min | 88,806 | 2458386 to 2460988 |
| K2 | ktwo220221272 | 1 | 29 min | 3,222 | 2457393 to 2457471 |

## K2-384 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | not recovered (fold SNR 4.47) | — | — | — | — | — | — | — | not run |
| K2 | 22 | not recovered (fold SNR 6.05) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.47; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.05; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-384 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 4.22) | — | — | — | — | — | — | — | not run |
| K2 | 17 | not recovered (fold SNR 5.26) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.22; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.26; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-384 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 4.07) | — | — | — | — | — | — | — | not run |
| K2 | 9 | not recovered (fold SNR 4.36) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.07; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.36; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-384 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |
| K2 | 8 | not recovered (fold SNR 3.91) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.91; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-384 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 5.52) | — | — | — | — | — | — | — | not run |
| K2 | 6 | folded (SNR 9.32) | — | 0.06735 +0.00706 −0.00632 | 89.35 +0.33 −0.21 | 0.543 +0.169 −0.280 | 47.76 +1.61 −1.36 | 1.997 +0.223 −0.240 | 4536 +1001 −811 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.52; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 5 transits folded at one period: T0 2457433.48408 ± 0.00126, P 13.6279812 ± 0.00076 d, 4770 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-384 f folded, K2](figures/K2-384_f_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-384 b, K2-384 c, K2-384 d, K2-384 e, K2-384 f subtracted; 88,445 points over 2602.27 d, white noise 12610 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 8.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.83731 d | 7441 | 3.65 | 7.325 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 77.13674 d | 7444 | 3.65 | 7.324 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 80.4911 d | 5907 | 3.65 | 6.6 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 0.686013 d | 755 | 1.59 | 5.143 | 200 | candidate |
| 1.931291 d | 1173 | 1.79 | 5.066 | 72 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-384 b, K2-384 c, K2-384 d, K2-384 e, K2-384 f subtracted; 3,097 points over 78.0288 d, white noise 1004 ppm; periods 0.5 to 39.014 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.3073 d | 25240 | 3.25 | 30.94 | 1 | threshold (1 transit with data) |
| 38.1196 d | 24730 | 3.08 | 30.4 | 1 | alias (1 transit with data) |
| 25.85808 d | 22070 | 2.32 | 25.62 | 1 | alias (1 transit with data; odd/even depths differ by 21.7σ (26236 and 163 ppm): an eclipsing binary at 51.7162 d?) |
| 19.70095 d | 16470 | 3.12 | 24.42 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 3, -11.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.6σ; odd/even depths differ by 20.8σ (480 and 25390 ppm): an eclipsing binary at 39.4019 d?) |
| 34.19057 d | 15560 | 2.93 | 24.41 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.7σ; odd/even depths differ by 21.1σ (25753 and 1609 ppm): an eclipsing binary at 68.3811 d?) |

![Periodogram, K2](figures/residual_k2.svg)

