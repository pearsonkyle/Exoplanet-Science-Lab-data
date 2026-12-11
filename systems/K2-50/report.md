# K2-50

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 363444743 | 2 | 2 min | 30,989 | 2459527 to 2460285 |
| K2 | ktwo201833600 | 1 | 29 min | 3,382 | 2456810 to 2456890 |

## EPIC 201833600 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.87) | — | — | — | — | — | — | — | not run |
| K2 | 19 | not recovered (fold SNR 5.81) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.87; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.81; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-50 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| K2 | 9 | folded (SNR 7.84) | — | 0.02516 +0.00296 −0.00313 | 89.17 +0.54 −0.61 | 0.345 +0.233 −0.225 | 23.76 +1.57 −1.56 | 2.667 +0.256 −0.313 | 633 +158 −148 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 9 transits folded at one period: T0 2456854.09557 ± 0.00384, P 8.7590488 ± 0.00146 d, 844 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-50 b folded, K2](figures/K2-50_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201833600 c, K2-50 b subtracted; 30,876 points over 758.958 d, white noise 9661 ppm; periods 0.5 to 36.8 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.936992 d | 3218 | 0.643 | 5.997 | 23 | candidate |
| 3.645053 d | 3647 | 1.03 | 5.932 | 11 | candidate |
| 0.9640506 d | 1503 | 1.46 | 5.903 | 45 | candidate (one transit deviates (epoch 776, 3.4σ; another planet's transit or a gap's edge?)) |
| 1.059072 d | 2673 | 0.502 | 5.883 | 41 | candidate |
| 4.841034 d | 5758 | 0.437 | 5.883 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201833600 c, K2-50 b subtracted; 3,303 points over 79.9292 d, white noise 486.1 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.39607 d | 2941 | 2.15 | 10.19 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 36.41505 d | 1425 | 4.5 | 9.152 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 32.80656 d | 1804 | 1.87 | 7.778 | 3 | candidate (single event: one transit carries 61% of the SNR²; odd/even depths differ by 3.0σ (722 and 2180 ppm): an eclipsing binary at 65.6131 d?) |
| 31.58127 d | 1192 | 2.86 | 7.46 | 3 | candidate (single event: one transit carries 71% of the SNR²) |
| 18.74762 d | 1980 | 0.831 | 7.396 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

