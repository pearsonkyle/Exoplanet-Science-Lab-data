# Kepler-1133

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275569784 | 2 | 2 min | 36,273 | 2460507 to 2460559 |
| Kepler | kplr007286911 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1133 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.7) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 22.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 125 transits folded at one period: T0 2455699.20121 ± 0.00136, P 11.5555717 ± 0.0000374 d, 388 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1133 b subtracted; 36,111 points over 52.6538 d, white noise 19080 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.08128 d | 14410 | 0.645 | 5.862 | 4 | candidate |
| 7.15992 d | 7286 | 1.49 | 5.619 | 7 | candidate |
| 3.176024 d | 5467 | 0.893 | 5.526 | 17 | candidate |
| 26.05538 d | 13950 | 1.05 | 5.336 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 6.205802 d | 6007 | 1.21 | 5.082 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1133 b subtracted; 64,576 points over 1459.45 d, white noise 293.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.628649 d | 83.35 | 0.318 | 5.773 | 0 |  (0 transits with data) |
| 4.285847 d | 98.54 | 0.578 | 5.634 | 0 |  (0 transits with data) |
| 8.964213 d | 114.6 | 0.87 | 5.605 | 0 |  (0 transits with data) |
| 5.043992 d | 94.35 | 0.72 | 5.598 | 0 |  (0 transits with data) |
| 8.815891 d | 91.17 | 1.36 | 5.587 | 112 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

