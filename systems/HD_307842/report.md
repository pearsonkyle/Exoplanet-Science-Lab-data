# HD 307842

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 460984940 | 7 | 2 min | 125,637 | 2458570 to 2460775 |

## TOI-784 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | folded (SNR 30.2) | — | 0.01918 +0.00035 −0.00036 | 88.47 +0.98 −0.94 | 0.241 +0.132 −0.152 | 9.01 +0.24 −0.36 | 2.350 +0.020 −0.022 | 368 +14 −14 | ok, 63 windows |

TESS: too shallow to time transit by transit; all 70 transits folded at one period: T0 2459672.25659 ± 0.0021, P 2.7970365 ± 0.00000923 d, 354 ppm in the fold.

**Timing:** no transit could be timed one by one.

![TOI-784 b folded, TESS](figures/TOI-784_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-784 b subtracted; 125,191 points over 2204.71 d, white noise 586.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.650573 d | 75.07 | 0.671 | 5.131 | 108 | alias (odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (121 and 32 ppm): an eclipsing binary at 3.3011 d?) |
| 18.98469 d | 124.3 | 3.29 | 4.975 | 9 | candidate |
| 1.253979 d | 71.46 | 0.481 | 4.784 | 142 | candidate |
| 2.120735 d | 75.22 | 0.73 | 4.711 | 82 | candidate |
| 0.6910111 d | 44.71 | 0.598 | 4.451 | 254 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

