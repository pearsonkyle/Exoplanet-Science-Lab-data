# Kepler-1676

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158422963 | 11 | 30 min, 10 min, 2 min | 103,009 | 2458683 to 2460559 |
| Kepler | kplr007810483 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1676 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 34.9) | — | 0.02039 +0.00059 −0.00058 | 88.69 +0.10 −0.10 | 0.882 +0.016 −0.019 | 38.51 +2.45 −2.13 | 3.039 +0.084 −0.073 | 416 +24 −23 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455697.13802 ± 0.00239, P 29.9221541 ± 0.000169 d, 312 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1676 b folded, Kepler](figures/Kepler-1676_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1676 b subtracted; 102,456 points over 1875.84 d, white noise 5525 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.54732 d | 5616 | 4.42 | 6.962 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 61.59002 d | 2856 | 5.23 | 6.943 | 5 | candidate |
| 68.63261 d | 3848 | 2.9 | 6.41 | 4 | candidate |
| 14.32297 d | 1286 | 3.6 | 5.622 | 18 | candidate |
| 9.005011 d | 1070 | 3.33 | 5.495 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1676 b subtracted; 65,015 points over 1470.42 d, white noise 124.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.94211 d | 53.71 | 1.75 | 6.346 | 77 | candidate |
| 18.85575 d | 52.19 | 1.65 | 5.784 | 72 | candidate |
| 17.73892 d | 48.13 | 1.78 | 5.551 | 70 | candidate |
| 1.180588 d | 21.67 | 0.544 | 5.488 | 0 |  (0 transits with data) |
| 8.471162 d | 32.15 | 1.78 | 5.435 | 154 | alias (odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (12 and 53 ppm): an eclipsing binary at 16.9423 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

