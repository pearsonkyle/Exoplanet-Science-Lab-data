# K2-391

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 9054633 | 3 | 2 min | 40,823 | 2459448 to 2460828 |
| K2 | ktwo246074314 | 1 | 29 min | 3,110 | 2457739 to 2457817 |

## K2-391 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| K2 | 16 | folded (SNR 14.3) | — | 0.04932 +0.01418 −0.00504 | 81.82 +1.00 −0.33 | 0.997 +0.018 −0.011 | 7.04 +0.93 −0.33 | 1.635 +0.194 −0.223 | 2433 +1600 −472 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 17 transits folded at one period: T0 2457778.49944 ± 0.00228, P 4.6222380 ± 0.000467 d, 432 ppm in the fold.

K2 fit: rprs sits at the edge of its prior.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-391 b folded, K2](figures/K2-391_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-391 b subtracted; 40,632 points over 1380.33 d, white noise 2804 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.000579 d | 1797 | 0.283 | 5.84 | 16 | candidate |
| 1.492713 d | 1047 | 0.295 | 5.381 | 38 | candidate |
| 2.638202 d | 815.7 | 0.836 | 5.323 | 21 | candidate |
| 2.172189 d | 597.4 | 1.26 | 5.292 | 27 | candidate |
| 3.357146 d | 709.1 | 1.28 | 5.262 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-391 b subtracted; 3,010 points over 78.131 d, white noise 129.7 ppm; periods 0.5 to 39.065 d; the periodogram's noise floor is SNR 11.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.91374 d | 5947 | 4.58 | 66.69 | 1 | threshold (1 transit with data) |
| 35.41352 d | 6339 | 3.41 | 63.55 | 1 | alias (1 transit with data) |
| 33.69961 d | 6570 | 2.87 | 61.57 | 1 | alias (1 transit with data; odd/even depths differ by 36.2σ (184 and 6638 ppm): an eclipsing binary at 67.3992 d?) |
| 25.56526 d | 6736 | 2.33 | 57.6 | 1 | alias (1 transit with data) |
| 25.85164 d | 7292 | 1.81 | 56.97 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

