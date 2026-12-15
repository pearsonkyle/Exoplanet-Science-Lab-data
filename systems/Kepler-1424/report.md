# Kepler-1424

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122706631 | 9 | 30 min, 10 min, 2 min | 88,392 | 2458683 to 2460559 |
| Kepler | kplr005096590 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1424 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 11.2) | — | 0.00907 +0.00052 −0.00052 | 89.43 +0.38 −0.36 | 0.385 +0.193 −0.249 | 38.38 +3.05 −3.50 | 5.424 +0.327 −0.341 | 82 +10 −9 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455680.95242 ± 0.00523, P 29.6093675 ± 0.000367 d, 79.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1424 b folded, Kepler](figures/Kepler-1424_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1424 b subtracted; 87,947 points over 1875.84 d, white noise 4867 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.56056 d | 13610 | 1.47 | 11.46 | 1 |  (1 transit with data) |
| 84.34286 d | 8386 | 2.23 | 8.932 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 86.51759 d | 8377 | 1.46 | 8.117 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 94.51437 d | 7836 | 1.73 | 8.07 | 2 | alias (single event: one transit carries 83% of the SNR²) |
| 89.77875 d | 6607 | 1.73 | 7.73 | 3 | alias (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1424 b subtracted; 64,561 points over 1459.45 d, white noise 138.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.42169 d | 111.2 | 2.18 | 6.758 | 23 | candidate |
| 98.03707 d | 155.3 | 1.89 | 6.727 | 13 | candidate |
| 15.68018 d | 89.38 | 0.789 | 6.025 | 0 |  (0 transits with data) |
| 4.732838 d | 31.93 | 1.62 | 5.764 | 270 | candidate |
| 11.27185 d | 19.16 | 8.51 | 5.604 | 123 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

