# Kepler-1734

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138636741 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr006131236 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1734 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 196 | folded (SNR 25.1) | — | 0.01863 +0.00056 −0.00063 | 87.58 +0.64 −0.53 | 0.576 +0.077 −0.117 | 13.68 +1.06 −1.01 | 3.195 +0.070 −0.059 | 347 +21 −23 | ok, 193 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 213 transits folded at one period: T0 2455691.58273 ± 0.0027, P 6.7968357 ± 0.0000436 d, 319 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1734 b folded, Kepler](figures/Kepler-1734_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1734 b subtracted; 36,397 points over 52.6538 d, white noise 49800 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5442349 d | 10490 | 0.252 | 4.971 | 94 | candidate |
| 5.03799 d | 17420 | 0.765 | 4.928 | 11 | candidate |
| 1.086531 d | 8662 | 0.703 | 4.912 | 48 | candidate |
| 1.182084 d | 13650 | 0.31 | 4.818 | 42 | candidate |
| 4.751392 d | 12350 | 1.59 | 4.772 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1734 b subtracted; 64,554 points over 1459.45 d, white noise 390.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.93402 d | 149.3 | 1.51 | 6.138 | 105 | candidate |
| 91.36256 d | 276 | 2.83 | 5.591 | 14 | candidate |
| 5.966845 d | 126.8 | 0.854 | 5.563 | 0 |  (0 transits with data) |
| 0.5180467 d | 57.94 | 0.294 | 5.103 | 0 |  (0 transits with data) |
| 3.525878 d | 76.58 | 1.13 | 5.07 | 106 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

