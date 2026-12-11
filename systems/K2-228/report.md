# K2-228

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98751904 | 2 | 2 min | 25,705 | 2459554 to 2460799 |
| K2 | ktwo228798746 | 1 | 29 min | 2,413 | 2457583 to 2457652 |

## K2-228 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| K2 | 19 | folded (SNR 12.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 26 transits folded at one period: T0 2457618.27749 ± 0.00101, P 2.6978718 ± 0.000137 d, 351 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-228 b subtracted; 25,571 points over 1244.84 d, white noise 8846 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 7.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.13639 d | 76080 | 1.78 | 23.63 | 2 | residue (single event: one transit carries 98% of the SNR²; odd/even depths differ by 13.0σ (16999 and 77485 ppm): an eclipsing binary at 26.2728 d?) |
| 12.85983 d | 76070 | 1.78 | 23.63 | 2 | residue (single event: one transit carries 98% of the SNR²; odd/even depths differ by 13.0σ (16997 and 77485 ppm): an eclipsing binary at 25.7197 d?) |
| 12.59468 d | 76070 | 1.78 | 23.63 | 2 | residue (single event: one transit carries 98% of the SNR²; odd/even depths differ by 13.0σ (16996 and 77485 ppm): an eclipsing binary at 25.1894 d?) |
| 12.72588 d | 76260 | 1.78 | 23.63 | 2 | residue (single event: one transit carries 98% of the SNR²) |
| 12.99664 d | 76260 | 1.78 | 23.63 | 2 | residue (single event: one transit carries 98% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-228 b subtracted; 2,348 points over 69.0389 d, white noise 107.5 ppm; periods 0.5 to 29.421 d; the periodogram's noise floor is SNR 10.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.86199 d | 3959 | 1.87 | 40.3 | 1 | alias (1 transit with data) |
| 21.48849 d | 4075 | 2.4 | 36.76 | 1 |  (1 transit with data) |
| 25.65105 d | 3750 | 2.55 | 36.67 | 1 | alias (1 transit with data; odd/even depths differ by 22.4σ (3728 and 83 ppm): an eclipsing binary at 51.3021 d?) |
| 19.5306 d | 3385 | 1.17 | 36.38 | 1 | alias (1 transit with data) |
| 19.76164 d | 3624 | 2.76 | 35.48 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

