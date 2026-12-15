# Kepler-1559

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63213956 | 4 | 2 min | 72,896 | 2460313 to 2460559 |
| Kepler | kplr006607644 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1559 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 103 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 1373 | folded (SNR 15.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1472 transits folded at one period: T0 2455694.10298 ± 0.00119, P 0.9719155 ± 0.00000274 d, 68.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1559 b subtracted; 72,539 points over 246.344 d, white noise 13790 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5287228 d | 1359 | 1.45 | 7.518 | 194 | threshold |
| 0.7935768 d | 1321 | 1.72 | 6.513 | 128 | alias |
| 1.587298 d | 2258 | 1.22 | 6.466 | 64 | candidate |
| 1.057574 d | 2166 | 0.872 | 6.425 | 97 | alias |
| 1.190436 d | 1946 | 1.21 | 6.374 | 84 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1559 b subtracted; 64,592 points over 1459.45 d, white noise 242.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.217255 d | 76.15 | 0.329 | 5.547 | 0 |  (0 transits with data) |
| 1.199029 d | 39.16 | 0.562 | 5.113 | 0 |  (0 transits with data) |
| 0.8865479 d | 37.6 | 0.446 | 5.094 | 0 |  (0 transits with data) |
| 3.59696 d | 40.1 | 1.6 | 5.078 | 356 | candidate |
| 0.7698157 d | 53.5 | 0.185 | 5.023 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

