# Kepler-1478

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138097834 | 1 | 2 min | 18,409 | 2460507 to 2460533 |
| Kepler | kplr006368230 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1478 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.35) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 9.35) | — | 0.01342 +0.00082 −0.00074 | 89.08 +0.47 −0.33 | 0.453 +0.131 −0.228 | 28.31 +1.86 −1.72 | 6.397 +0.300 −0.437 | 180 +23 −19 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 56 transits folded at one period: T0 2455686.71659 ± 0.00674, P 26.0842355 ± 0.000417 d, 176 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1478 b folded, Kepler](figures/Kepler-1478_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1478 b subtracted; 18,337 points over 26.5848 d, white noise 42290 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9361015 d | 10960 | 0.737 | 5.388 | 25 | alias |
| 2.880833 d | 8860 | 2.31 | 4.891 | 10 | candidate |
| 1.164564 d | 14740 | 0.463 | 4.888 | 18 | candidate |
| 0.5263038 d | 8601 | 0.461 | 4.644 | 48 | candidate |
| 6.362927 d | 14770 | 2.27 | 4.583 | 4 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1478 b subtracted; 64,565 points over 1459.45 d, white noise 408.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.110357 d | 109.9 | 0.407 | 5.471 | 0 |  (0 transits with data) |
| 24.51402 d | 242.7 | 0.892 | 5.326 | 0 |  (0 transits with data) |
| 5.382551 d | 106.9 | 0.974 | 5.097 | 0 |  (0 transits with data) |
| 8.602747 d | 120.6 | 1.15 | 5.003 | 49 | candidate |
| 3.025058 d | 64.97 | 1.37 | 4.973 | 349 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

