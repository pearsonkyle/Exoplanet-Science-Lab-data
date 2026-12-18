# Kepler-42

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63126862 | 9 | 2 min | 161,064 | 2458683 to 2460559 |

## Kepler-42 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 186 | not recovered (fold SNR 6.71) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.71; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-42 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 494 | folded (SNR 9.08) | — | 0.03650 +0.00260 −0.00274 | 86.82 +2.19 −2.98 | 0.397 +0.252 −0.269 | 7.12 +0.83 −1.10 | 0.459 +0.041 −0.034 | 1333 +197 −193 | ok, 495 windows |

TESS: too shallow to time transit by transit; all 538 transits folded at one period: T0 2459621.22573 ± 0.000547, P 0.4532863 ± 4.58e-7 d, 1610 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 201600 m/s, mass < 624.9 M Jup (95%), e held.

![Kepler-42 c folded, TESS](figures/Kepler-42_c_tess_fold.svg)

## Kepler-42 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 121 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-42 b, Kepler-42 c, Kepler-42 d subtracted; 160,412 points over 1875.85 d, white noise 13130 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.21778 d | 12100 | 0.463 | 6.715 | 5 | candidate |
| 85.80014 d | 12600 | 0.462 | 6.355 | 4 | candidate |
| 87.29289 d | 13560 | 0.503 | 6.267 | 3 | candidate |
| 98.85077 d | 15010 | 0.764 | 6.212 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 11.79235 d | 5763 | 0.444 | 6.025 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

