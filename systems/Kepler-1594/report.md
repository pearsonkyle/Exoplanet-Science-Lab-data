# Kepler-1594

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270695341 | 2 | 2 min | 33,529 | 2460507 to 2460559 |
| Kepler | kplr010669994 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1594 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 495 | folded (SNR 10.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 531 transits folded at one period: T0 2455693.25734 ± 0.00175, P 2.7160358 ± 0.0000113 d, 75.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1594 b subtracted; 33,368 points over 52.654 d, white noise 18330 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.664035 d | 7734 | 0.289 | 5.45 | 28 | candidate |
| 1.808297 d | 7239 | 0.336 | 5.28 | 26 | alias |
| 3.327023 d | 9584 | 0.335 | 5.143 | 14 | candidate |
| 2.633655 d | 3457 | 1.77 | 4.941 | 19 | unstable |
| 2.501619 d | 5826 | 0.602 | 4.868 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1594 b subtracted; 64,588 points over 1459.45 d, white noise 261.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.318319 d | 59.69 | 0.548 | 5.07 | 0 |  (0 transits with data) |
| 1.806965 d | 43.18 | 0.781 | 4.924 | 0 |  (0 transits with data) |
| 3.84164 d | 45.34 | 1.51 | 4.916 | 337 | candidate |
| 1.517 d | 48.61 | 0.511 | 4.914 | 0 |  (0 transits with data) |
| 2.36089 d | 38.3 | 1.1 | 4.577 | 138 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

