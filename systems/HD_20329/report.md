# HD 20329

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 333657795 | 5 | 2 min, 10 min | 63,092 | 2459448 to 2460259 |

## HD 20329 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 114 | folded (SNR 20.4) | — | 0.01443 +0.00043 −0.00047 | 76.04 +0.59 −0.58 | 0.824 +0.015 −0.017 | 3.42 +0.09 −0.09 | 1.270 +0.038 −0.037 | 208 +13 −13 | ok, 114 windows |

TESS: too shallow to time transit by transit; all 134 transits folded at one period: T0 2459853.68062 ± 0.00107, P 0.9260623 ± 0.00000421 d, 179 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 20329 b folded, TESS](figures/HD_20329_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 20329 b subtracted; 62,835 points over 811.688 d, white noise 428.4 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 7.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.57014 d | 2801 | 4.95 | 31.95 | 1 | alias (1 transit with data; odd/even depths differ by 19.2σ (2760 and 433 ppm): an eclipsing binary at 117.1403 d?; odd/even transits offset by 123.4 min (6.9σ): an eccentric eclipsing binary at 117.1403 d?) |
| 63.4523 d | 2737 | 4.95 | 31.94 | 1 | alias (1 transit with data) |
| 54.38768 d | 2737 | 4.95 | 31.94 | 1 | alias (1 transit with data) |
| 69.21504 d | 2872 | 4.95 | 31.94 | 1 | alias (1 transit with data; odd/even depths differ by 12.6σ (2761 and 644 ppm): an eclipsing binary at 138.4301 d?; odd/even transits offset by 140.5 min (16.5σ): an eccentric eclipsing binary at 138.4301 d?) |
| 40.07443 d | 2745 | 4.54 | 31.59 | 1 | alias (1 transit with data; odd/even depths differ by 18.9σ (2730 and 431 ppm): an eclipsing binary at 80.1489 d?; odd/even transits offset by 119.3 min (6.2σ): an eccentric eclipsing binary at 80.1489 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

