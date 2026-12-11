# K2-22

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 363445338 | 3 | 2 min | 47,342 | 2459527 to 2460285 |

## K2-22 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 173 | not recovered (fold SNR 4.8) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.8; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-22 b subtracted; 47,182 points over 758.929 d, white noise 15330 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.21564 d | 5976 | 1.52 | 5.731 | 6 | candidate |
| 5.096072 d | 3014 | 2.35 | 5.475 | 14 | alias |
| 1.535356 d | 3579 | 0.523 | 5.443 | 44 | candidate |
| 2.148906 d | 3995 | 0.586 | 5.133 | 28 | candidate |
| 1.376596 d | 2090 | 1.19 | 5.112 | 50 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

