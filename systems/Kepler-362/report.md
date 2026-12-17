# Kepler-362

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63069779 | 4 | 2 min | 67,748 | 2460313 to 2460559 |
| Kepler | kplr010404582 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-362 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 133 | folded (SNR 8.87) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455695.28444 ± 0.00206, P 10.3273256 ± 0.0000505 d, 109 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-362 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 16.6) | — | 0.01619 +0.00084 −0.00062 | 89.58 +0.28 −0.42 | 0.421 +0.264 −0.261 | 57.64 +4.97 −11.06 | 4.648 +0.124 −0.136 | 262 +28 −20 | ok, 37 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455686.81364 ± 0.00399, P 37.8659440 ± 0.000359 d, 238 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-362 c folded, Kepler](figures/Kepler-362_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-362 b, Kepler-362 c subtracted; 67,360 points over 246.343 d, white noise 14620 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.50445 d | 6739 | 0.528 | 6.053 | 12 | candidate |
| 0.7112532 d | 2006 | 0.521 | 5.958 | 129 | candidate |
| 0.5748958 d | 1928 | 0.432 | 5.843 | 163 | candidate |
| 2.000636 d | 1491 | 2.48 | 5.733 | 48 | candidate |
| 7.453331 d | 3992 | 1.23 | 5.686 | 12 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-362 b, Kepler-362 c subtracted; 64,622 points over 1459.45 d, white noise 236.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.791515 d | 75.52 | 0.529 | 5.537 | 0 |  (0 transits with data) |
| 9.089585 d | 76.77 | 1.21 | 5.533 | 66 | candidate |
| 6.515293 d | 75.87 | 0.844 | 5.349 | 0 |  (0 transits with data) |
| 3.534991 d | 70.25 | 0.562 | 5.278 | 0 |  (0 transits with data) |
| 2.935735 d | 51.47 | 0.83 | 5.269 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

