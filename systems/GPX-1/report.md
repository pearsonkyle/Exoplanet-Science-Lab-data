# GPX-1

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 245392284 | 3 | 30 min, 2 min | 32,805 | 2458791 to 2460636 |

## GPX-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 20.3) | — | 0.08532 +0.00335 −0.00274 | 79.79 +1.09 −1.00 | 0.812 +0.030 −0.038 | 4.57 +0.34 −0.27 | 2.140 +0.091 −0.082 | 7280 +584 −460 | ok, 27 windows |

TESS: too shallow to time transit by transit; all 47 transits folded at one period: T0 2459714.05547 ± 0.00137, P 1.7445636 ± 0.00000449 d, 6920 ppm in the fold.

**Timing:** no transit could be timed one by one.

![GPX-1 b folded, TESS](figures/GPX-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GPX-1 b subtracted; 32,610 points over 1845.33 d, white noise 8992 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.95608 d | 7130 | 5.5 | 6.732 | 5 | candidate (single event: one transit carries 51% of the SNR²) |
| 41.59969 d | 11110 | 3.92 | 5.818 | 2 | untested (single event: one transit carries 71% of the SNR²) |
| 2.229673 d | 1244 | 5.64 | 5.811 | 31 | unstable |
| 0.7455803 d | 779.6 | 4.49 | 5.646 | 91 | alias |
| 0.9216045 d | 1066 | 1.97 | 5.458 | 75 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

