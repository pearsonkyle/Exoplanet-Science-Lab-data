# K2-137

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 98720702 | 2 | 2 min | 25,724 | 2459554 to 2460799 |

## K2-137 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 198 | not recovered (fold SNR 2.14) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.14; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-137 b subtracted; 25,606 points over 1244.91 d, white noise 7737 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.975948 d | 4564 | 1.08 | 6.37 | 7 | candidate |
| 6.123912 d | 4272 | 1.16 | 6.215 | 6 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.626082 d | 2318 | 0.79 | 5.645 | 24 | candidate |
| 0.6253832 d | 1421 | 0.92 | 5.644 | 55 | candidate |
| 0.8415418 d | 2903 | 0.269 | 5.575 | 43 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

