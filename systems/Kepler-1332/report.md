# Kepler-1332

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159578257 | 9 | 30 min, 10 min, 2 min | 84,958 | 2458683 to 2460559 |
| Kepler | kplr008095441 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1332 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 20.2) | — | 0.01571 +0.00054 −0.00054 | 87.82 +0.11 −0.11 | 0.875 +0.014 −0.015 | 22.95 +0.90 −0.83 | 2.040 +0.074 −0.070 | 247 +17 −17 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 123 transits folded at one period: T0 2455697.56009 ± 0.00177, P 11.8745736 ± 0.0000499 d, 174 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (20 velocities: Gaia RVS, 20): the sets are too coarse for this planet: K < 8550 m/s, mass < 100.3 M Jup (95%), e held.

![Kepler-1332 b folded, Kepler](figures/Kepler-1332_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1332 b subtracted; 84,511 points over 1875.84 d, white noise 5818 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.91637 d | 5284 | 2.08 | 5.792 | 3 | alias |
| 64.69647 d | 6487 | 2.08 | 5.699 | 3 | candidate |
| 62.53211 d | 4824 | 1.92 | 5.612 | 4 | candidate |
| 48.41394 d | 3530 | 2.08 | 5.403 | 5 | candidate |
| 4.561768 d | 1834 | 0.637 | 5.109 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1332 b subtracted; 64,566 points over 1459.45 d, white noise 166.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.26275 d | 152.6 | 2.1 | 6.966 | 17 | alias |
| 12.76257 d | 57.6 | 2.51 | 6.914 | 101 | candidate |
| 3.858139 d | 27.89 | 2.24 | 5.933 | 349 | candidate (inconsistent depths: χ²/dof 1.5) |
| 8.940534 d | 38.31 | 2.5 | 5.651 | 149 | alias |
| 3.787539 d | 34.43 | 1.31 | 5.541 | 233 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

