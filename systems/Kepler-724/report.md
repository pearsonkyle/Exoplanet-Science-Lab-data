# Kepler-724

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270521439 | 2 | 2 min | 35,656 | 2460507 to 2460559 |
| Kepler | kplr008628973 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-724 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.5) | — | — | — | — | — | — | — | not run |
| Kepler | 402 | folded (SNR 118) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 434 transits folded at one period: T0 2455693.82144 ± 0.00148, P 3.3149430 ± 0.0000117 d, 1260 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-724 b subtracted; 35,495 points over 52.6539 d, white noise 26040 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.20625 d | 9198 | 0.441 | 5.336 | 23 | alias |
| 0.8962684 d | 6527 | 0.337 | 5.202 | 57 | candidate |
| 13.1554 d | 12070 | 1.31 | 5.193 | 4 | candidate (single event: one transit carries 60% of the SNR²) |
| 1.336502 d | 8171 | 0.313 | 5.049 | 37 | alias |
| 0.5813933 d | 5220 | 0.314 | 4.935 | 86 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-724 b subtracted; 64,550 points over 1459.45 d, white noise 338.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.46226 d | 128.1 | 1.39 | 5.62 | 85 | candidate |
| 1.586803 d | 102 | 0.231 | 5.244 | 0 |  (0 transits with data) |
| 16.77655 d | 92.19 | 3 | 5.11 | 76 | alias |
| 0.7648116 d | 69.32 | 0.221 | 4.994 | 0 |  (0 transits with data) |
| 1.971851 d | 68.94 | 0.507 | 4.753 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

