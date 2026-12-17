# Kepler-716

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159377404 | 3 | 2 min | 49,895 | 2460480 to 2460559 |
| Kepler | kplr007678434 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-716 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 59.2) | — | 0.03006 +0.00070 −0.00049 | 89.56 +0.30 −0.35 | 0.200 +0.143 −0.133 | 25.76 +0.62 −0.89 | 3.099 +0.051 −0.068 | 903 +42 −29 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455690.14956 ± 0.00258, P 10.3717168 ± 0.0000634 d, 1040 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-716 b folded, Kepler](figures/Kepler-716_b_kepler_fold.svg)

## Kepler-716 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.48) | — | — | — | — | — | — | — | not run |
| Kepler | 326 | folded (SNR 14.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 364 transits folded at one period: T0 2455693.28580 ± 0.000949, P 3.9699741 ± 0.00000895 d, 254 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-716 b, Kepler-716 c subtracted; 49,610 points over 79.318 d, white noise 28130 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.34418 d | 9356 | 2.06 | 5.625 | 6 | candidate |
| 5.430446 d | 8661 | 1.04 | 5.492 | 13 | candidate |
| 2.111219 d | 9923 | 0.316 | 5.402 | 32 | candidate |
| 0.9258471 d | 6282 | 0.335 | 5.391 | 75 | candidate |
| 0.8236235 d | 4806 | 0.474 | 5.187 | 84 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-716 b, Kepler-716 c subtracted; 64,567 points over 1459.45 d, white noise 398.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.21196 d | 383.7 | 2.68 | 7.372 | 15 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 12, 6.7σ; another planet's transit or a gap's edge?)) |
| 50.08563 d | 295.5 | 2.01 | 6.393 | 27 | candidate |
| 7.958959 d | 155.8 | 1.09 | 6.358 | 32 | alias |
| 6.146932 d | 81.97 | 2.76 | 6.08 | 215 | candidate |
| 1.577711 d | 94.38 | 0.439 | 5.486 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

