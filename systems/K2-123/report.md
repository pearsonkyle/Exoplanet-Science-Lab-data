# K2-123

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 197249801 | 4 | 2 min | 62,521 | 2459500 to 2460286 |

## K2-123 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.85) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.85; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-123 b subtracted; 62,306 points over 785.185 d, white noise 7815 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7056928 d | 1364 | 0.407 | 5.891 | 123 | candidate |
| 19.04101 d | 5948 | 0.614 | 5.633 | 4 | candidate |
| 12.61405 d | 4423 | 0.622 | 5.631 | 7 | candidate |
| 3.60892 d | 2376 | 0.622 | 5.512 | 25 | candidate |
| 1.904664 d | 1774 | 0.545 | 5.496 | 47 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

