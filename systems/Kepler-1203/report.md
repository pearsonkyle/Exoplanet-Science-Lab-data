# Kepler-1203

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63449012 | 4 | 2 min | 73,280 | 2460313 to 2460559 |
| Kepler | kplr008235924 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1203 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 173 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 2256 | folded (SNR 46.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2424 transits folded at one period: T0 2455694.18006 ± 0.00106, P 0.5879998 ± 0.00000148 d, 235 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1203 b subtracted; 72,940 points over 246.344 d, white noise 14630 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.733118 d | 3135 | 2.08 | 5.92 | 16 | candidate |
| 1.02756 d | 2367 | 0.511 | 5.606 | 101 | candidate |
| 13.1113 d | 5284 | 1.19 | 5.059 | 7 | candidate |
| 2.240256 d | 2440 | 0.915 | 5.044 | 43 | candidate |
| 1.11169 d | 2623 | 0.334 | 4.761 | 91 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1203 b subtracted; 64,574 points over 1459.45 d, white noise 331 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.43265 d | 252.5 | 0.735 | 6.518 | 0 |  (0 transits with data) |
| 98.77964 d | 272.9 | 2.56 | 6.223 | 14 | residue |
| 2.689188 d | 94.26 | 0.528 | 5.713 | 0 |  (0 transits with data) |
| 1.29798 d | 86.04 | 0.299 | 5.649 | 0 |  (0 transits with data) |
| 6.363425 d | 124.1 | 0.702 | 5.615 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

