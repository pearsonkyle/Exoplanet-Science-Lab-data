# Kepler-601

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351801933 | 8 | 30 min, 10 min, 2 min | 64,506 | 2458683 to 2460533 |
| Kepler | kplr006665695 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-601 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 251 | folded (SNR 55.3) | — | 0.01889 +0.00033 −0.00032 | 89.59 +0.30 −0.44 | 0.111 +0.112 −0.079 | 15.24 +0.29 −0.36 | 2.717 +0.062 −0.043 | 357 +12 −12 | ok, 236 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 270 transits folded at one period: T0 2455696.48946 ± 0.00236, P 5.3788629 ± 0.0000301 d, 395 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-601 b folded, Kepler](figures/Kepler-601_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-601 b subtracted; 64,100 points over 1849.77 d, white noise 6131 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.56236 d | 413100 | 0.231 | 95.94 | 0 | residue (0 transits with data) |
| 80.70302 d | 413700 | 0.231 | 95.89 | 0 | residue (0 transits with data) |
| 83.40593 d | 628600 | 0.326 | 94.65 | 0 | residue (0 transits with data) |
| 85.0166 d | 629800 | 0.304 | 94.65 | 0 | residue (0 transits with data) |
| 57.06711 d | 631100 | 0.276 | 94.65 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-601 b subtracted; 64,589 points over 1459.45 d, white noise 234.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.64673 d | 210.8 | 1.45 | 6.14 | 18 | candidate |
| 2.322515 d | 68.8 | 0.463 | 6.082 | 0 |  (0 transits with data) |
| 6.713366 d | 69.54 | 1.23 | 5.837 | 91 | candidate |
| 2.733337 d | 62.28 | 0.575 | 5.64 | 0 |  (0 transits with data) |
| 2.682009 d | 61.26 | 0.572 | 5.598 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

