# Kepler-641

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63006978 | 9 | 30 min, 10 min, 2 min, 3 min | 75,340 | 2458683 to 2460559 |
| Kepler | kplr007033671 | 16 | 29 min, 59 s | 99,214 | 2454965 to 2456424 |

## Kepler-641 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 35.4) | — | 0.01694 +0.00039 −0.00038 | 85.87 +0.24 −0.24 | 0.835 +0.015 −0.018 | 11.58 +0.49 −0.42 | 3.641 +0.066 −0.071 | 287 +13 −13 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 142 transits folded at one period: T0 2455697.67133 ± 0.00306, P 9.4896196 ± 0.000069 d, 213 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-641 b folded, Kepler](figures/Kepler-641_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-641 b subtracted; 74,955 points over 1875.84 d, white noise 16350 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.08342 d | 14090 | 2.78 | 8.986 | 5 | alias (single event: one transit carries 64% of the SNR²) |
| 96.18452 d | 19640 | 1.83 | 8.718 | 3 | alias (single event: one transit carries 66% of the SNR²) |
| 38.47369 d | 18340 | 1.83 | 8.694 | 4 | alias (single event: one transit carries 64% of the SNR²) |
| 64.12282 d | 18810 | 1.83 | 8.652 | 3 | alias (single event: one transit carries 66% of the SNR²) |
| 72.16184 d | 19660 | 1.83 | 8.295 | 2 | alias (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-641 b subtracted; 98,900 points over 1459.39 d, white noise 161.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5668161 d | 14.96 | 1.15 | 5.838 | 735 | candidate |
| 7.247481 d | 54.37 | 0.986 | 5.509 | 5 | candidate |
| 5.101443 d | 20.57 | 3.81 | 4.871 | 244 | alias |
| 3.087819 d | 46.39 | 0.449 | 4.869 | 9 | alias |
| 9.136398 d | 63.77 | 0.689 | 4.836 | 3 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

