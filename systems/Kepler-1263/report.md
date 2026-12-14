# Kepler-1263

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158270568 | 3 | 2 min | 46,011 | 2460480 to 2460559 |
| Kepler | kplr009880190 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1263 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 298 | folded (SNR 15.3) | — | 0.01202 +0.00042 −0.00041 | 89.05 +0.67 −0.74 | 0.224 +0.161 −0.158 | 13.40 +0.55 −0.57 | 2.532 +0.105 −0.089 | 145 +10 −10 | ok, 284 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 319 transits folded at one period: T0 2455694.28335 ± 0.00216, P 4.5513634 ± 0.0000234 d, 138 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1263 b folded, Kepler](figures/Kepler-1263_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1263 b subtracted; 45,755 points over 79.3178 d, white noise 18070 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.1606 d | 11290 | 3.31 | 7.24 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 30.45311 d | 7123 | 3.49 | 5.941 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 15.96873 d | 10470 | 1.15 | 5.662 | 4 | candidate (single event: one transit carries 50% of the SNR²) |
| 1.217806 d | 3861 | 0.576 | 5.465 | 54 | candidate |
| 3.407406 d | 4422 | 1.26 | 5.449 | 19 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1263 b subtracted; 64,570 points over 1459.45 d, white noise 312.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.747109 d | 85.1 | 0.33 | 5.489 | 0 |  (0 transits with data) |
| 2.020625 d | 82.27 | 0.416 | 5.48 | 0 |  (0 transits with data) |
| 3.187064 d | 78.5 | 0.696 | 5.398 | 0 |  (0 transits with data) |
| 1.587168 d | 62.12 | 0.489 | 5.11 | 0 |  (0 transits with data) |
| 2.76575 d | 70.39 | 0.639 | 4.989 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

