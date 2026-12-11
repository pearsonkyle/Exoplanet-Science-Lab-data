# KOI-4777

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158427808 | 7 | 2 min, 3 min | 108,222 | 2459391 to 2460533 |

## KOI-4777.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 419 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-4777.01 subtracted; 107,751 points over 1142.48 d, white noise 30980 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.7103 d | 14880 | 2.35 | 7.976 | 5 | candidate |
| 65.42143 d | 15300 | 2.59 | 7.758 | 4 | alias |
| 92.45631 d | 20670 | 2.85 | 7.615 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 73.96409 d | 17180 | 3.37 | 7.604 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 79.58358 d | 37170 | 1.13 | 7.221 | 2 | alias (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

