# Kepler-837

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164891482 | 3 | 2 min | 46,059 | 2460480 to 2460559 |
| Kepler | kplr009391208 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-837 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.21) | — | — | — | — | — | — | — | not run |
| Kepler | 83 | folded (SNR 27.1) | — | 0.02811 +0.00117 −0.00126 | 88.46 +0.20 −0.19 | 0.848 +0.027 −0.039 | 31.62 +3.06 −2.56 | 2.334 +0.069 −0.073 | 790 +67 −69 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 89 transits folded at one period: T0 2455695.16483 ± 0.00185, P 16.5604913 ± 0.0000729 d, 566 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-837 b folded, Kepler](figures/Kepler-837_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-837 b subtracted; 45,806 points over 79.3177 d, white noise 25940 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.11771 d | 10280 | 2.16 | 5.596 | 4 | candidate (single event: one transit carries 62% of the SNR²) |
| 21.51596 d | 14480 | 1.08 | 5.591 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.495328 d | 9130 | 0.218 | 5.539 | 45 | candidate |
| 1.745595 d | 6783 | 0.438 | 5.372 | 38 | candidate |
| 5.019465 d | 8777 | 0.806 | 5.279 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-837 b subtracted; 64,562 points over 1459.41 d, white noise 345.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.67779 d | 216.6 | 1.01 | 6.399 | 4 | candidate |
| 2.632802 d | 124.6 | 0.32 | 5.751 | 0 |  (0 transits with data) |
| 1.79984 d | 88.19 | 0.402 | 5.509 | 0 |  (0 transits with data) |
| 12.78283 d | 143.9 | 0.986 | 5.43 | 2 | candidate |
| 9.327041 d | 119.6 | 1.05 | 5.274 | 23 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

