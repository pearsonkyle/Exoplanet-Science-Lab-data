# Kepler-1681

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272602477 | 4 | 2 min | 69,264 | 2460313 to 2460559 |
| Kepler | kplr009661979 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1681 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.94) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | folded (SNR 15) | — | 0.01985 +0.00128 −0.00108 | 89.67 +0.22 −0.23 | 0.559 +0.196 −0.329 | 95.93 +15.27 −18.95 | 4.765 +0.174 −0.172 | 394 +52 −42 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 20 transits folded at one period: T0 2455692.62383 ± 0.00406, P 69.8956174 ± 0.000673 d, 371 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1681 b folded, Kepler](figures/Kepler-1681_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1681 b subtracted; 68,896 points over 246.344 d, white noise 16430 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.65882 d | 8777 | 0.687 | 5.927 | 7 | candidate |
| 35.65441 d | 8332 | 1.38 | 5.556 | 3 | candidate |
| 48.47823 d | 8843 | 1.93 | 5.53 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 64.63764 d | 9108 | 1.78 | 5.468 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 0.543247 d | 1352 | 0.972 | 5.466 | 177 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1681 b subtracted; 51,546 points over 1459.45 d, white noise 254.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.38253 d | 238 | 1.14 | 5.843 | 6 | candidate |
| 45.50393 d | 158 | 2.18 | 5.69 | 24 | candidate |
| 37.14341 d | 206.3 | 1.07 | 5.672 | 6 | candidate |
| 77.8782 d | 206.4 | 1.85 | 5.434 | 15 | candidate |
| 18.19312 d | 114.7 | 1.47 | 5.317 | 57 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

