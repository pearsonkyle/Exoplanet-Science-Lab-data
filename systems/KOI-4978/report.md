# KOI-4978

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120962288 | 2 | 2 min | 34,542 | 2460480 to 2460533 |
| Kepler | kplr003428127 | 14 | 29 min | 54,966 | 2455185 to 2456424 |

## KOI-4978 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 1202 | not recovered (fold SNR 4.22) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.22; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-4978 b subtracted; 34,334 points over 53.2488 d, white noise 34660 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.57535 d | 39580 | 0.485 | 6.604 | 3 | candidate |
| 1.860981 d | 9002 | 0.67 | 5.288 | 27 | candidate |
| 0.5582198 d | 5335 | 0.561 | 5.075 | 85 | candidate |
| 1.781902 d | 10770 | 0.439 | 5.018 | 26 | candidate |
| 0.8259727 d | 6769 | 0.477 | 4.959 | 60 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-4978 b subtracted; 54,808 points over 1238.54 d, white noise 454.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.812184 d | 169.5 | 1.04 | 5.405 | 12 | candidate |
| 0.8723564 d | 89.39 | 0.368 | 5.318 | 0 |  (0 transits with data) |
| 2.558456 d | 94.97 | 0.914 | 5.17 | 0 |  (0 transits with data) |
| 1.385595 d | 84.07 | 0.586 | 5.011 | 0 |  (0 transits with data) |
| 1.270659 d | 52.41 | 1.09 | 4.426 | 200 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

