# K2-338

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 186814470 | 5 | 2 min | 76,765 | 2459500 to 2460286 |
| K2 | ktwo211779390 | 2 | 29 min | 5,340 | 2457140 to 2458302 |

## K2-338 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.85) | — | — | — | — | — | — | — | not run |
| K2 | 31 | folded (SNR 12.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.85; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 34 transits folded at one period: T0 2457722.96443 ± 0.00147, P 3.8506370 ± 0.0000168 d, 317 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-338 b subtracted; 76,492 points over 785.113 d, white noise 4161 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8737692 d | 455.4 | 1.08 | 6.112 | 123 | candidate |
| 0.5021299 d | 698.8 | 0.264 | 6.032 | 209 | candidate |
| 1.311471 d | 652.1 | 0.725 | 5.835 | 81 | candidate |
| 0.6557268 d | 491.1 | 0.626 | 5.759 | 161 | candidate |
| 4.579327 d | 810.6 | 1.46 | 5.599 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-338 b subtracted; 5,180 points over 1162.24 d, white noise 155.2 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 9.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.29216 d | 3526 | 4.16 | 39.69 | 1 | alias (1 transit with data; odd/even depths differ by 14.5σ (1437 and 3615 ppm): an eclipsing binary at 102.5843 d?) |
| 67.322 d | 3320 | 4.59 | 39.68 | 1 | alias (1 transit with data) |
| 59.84178 d | 3320 | 4.59 | 39.68 | 1 | alias (1 transit with data) |
| 53.8576 d | 3320 | 4.59 | 39.68 | 1 | alias (1 transit with data) |
| 56.69133 d | 3512 | 4.16 | 39.65 | 1 | alias (1 transit with data; odd/even depths differ by 14.5σ (1442 and 3615 ppm): an eclipsing binary at 113.3827 d?) |

![Periodogram, K2](figures/residual_k2.svg)

