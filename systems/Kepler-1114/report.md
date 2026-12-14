# Kepler-1114

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268612417 | 8 | 30 min, 10 min, 2 min | 80,974 | 2458683 to 2460559 |
| Kepler | kplr009364609 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1114 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 4.47) | — | — | — | — | — | — | — | not run |
| Kepler | 90 | folded (SNR 21.7) | — | 0.01615 +0.00062 −0.00059 | 88.51 +0.14 −0.13 | 0.764 +0.040 −0.046 | 29.40 +1.44 −1.37 | 2.614 +0.124 −0.155 | 261 +20 −19 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 97 transits folded at one period: T0 2455693.26969 ± 0.002, P 14.9744032 ± 0.0000711 d, 224 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1114 b folded, Kepler](figures/Kepler-1114_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1114 b subtracted; 80,568 points over 1875.84 d, white noise 5413 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.8178 d | 129900 | 0.447 | 21.59 | 0 | threshold (0 transits with data) |
| 95.86662 d | 62920 | 0.334 | 16.82 | 0 |  (0 transits with data) |
| 80.40868 d | 43960 | 0.239 | 14.92 | 1 |  (1 transit with data) |
| 85.92776 d | 50740 | 0.58 | 13.76 | 0 | threshold (0 transits with data) |
| 82.9799 d | 27840 | 0.545 | 12.48 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1114 b subtracted; 64,589 points over 1459.45 d, white noise 186.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.595531 d | 40.36 | 0.502 | 5.544 | 0 |  (0 transits with data) |
| 1.993513 d | 39 | 0.662 | 5.525 | 0 |  (0 transits with data) |
| 10.23982 d | 53.28 | 1.87 | 5.488 | 125 | candidate |
| 1.939207 d | 59.46 | 0.271 | 5.458 | 0 |  (0 transits with data) |
| 2.4886 d | 56.83 | 0.38 | 5.428 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

