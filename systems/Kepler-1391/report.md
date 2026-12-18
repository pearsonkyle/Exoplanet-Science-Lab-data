# Kepler-1391

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271253957 | 10 | 30 min, 10 min, 2 min | 88,389 | 2458683 to 2460559 |
| Kepler | kplr009838468 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1391 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 11.5) | — | 0.01070 +0.00046 −0.00051 | 89.22 +0.15 −0.13 | 0.537 +0.062 −0.084 | 39.52 +2.03 −1.63 | 8.994 +0.222 −0.200 | 115 +10 −11 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455715.73034 ± 0.0084, P 54.4094656 ± 0.00108 d, 102 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1391 b folded, Kepler](figures/Kepler-1391_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1391 b subtracted; 87,944 points over 1875.84 d, white noise 7409 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.39898 d | 16300 | 0.625 | 8.01 | 2 | candidate |
| 31.65312 d | 9254 | 0.54 | 7.133 | 6 | candidate |
| 10.66388 d | 1528 | 4.35 | 6.318 | 25 | candidate |
| 49.69905 d | 3821 | 3.5 | 6.254 | 5 | candidate |
| 47.64959 d | 4554 | 2.29 | 6.037 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1391 b subtracted; 64,554 points over 1459.45 d, white noise 161.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.99259 d | 104.3 | 0.741 | 6.412 | 0 |  (0 transits with data) |
| 15.30345 d | 73.53 | 1.25 | 6.066 | 48 | candidate |
| 2.83972 d | 44.93 | 0.646 | 6.026 | 0 |  (0 transits with data) |
| 10.89802 d | 50.76 | 1.72 | 5.709 | 119 | alias |
| 11.80206 d | 58.45 | 1.33 | 5.672 | 85 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

