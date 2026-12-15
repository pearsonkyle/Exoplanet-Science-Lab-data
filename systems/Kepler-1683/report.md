# Kepler-1683

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274126997 | 2 | 2 min | 36,548 | 2460507 to 2460559 |
| Kepler | kplr008321314 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1683 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 88 | folded (SNR 18.6) | — | 0.01770 +0.00055 −0.00057 | 88.86 +0.19 −0.18 | 0.577 +0.061 −0.079 | 28.98 +1.43 −1.40 | 3.329 +0.076 −0.076 | 313 +20 −20 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 97 transits folded at one period: T0 2455699.59598 ± 0.00291, P 15.0336909 ± 0.000104 d, 284 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1683 b folded, Kepler](figures/Kepler-1683_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1683 b subtracted; 36,402 points over 52.6541 d, white noise 32200 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.870567 d | 12850 | 0.604 | 5.705 | 14 | candidate |
| 10.95694 d | 20950 | 0.605 | 5.602 | 5 | candidate |
| 4.852863 d | 14210 | 0.589 | 5.284 | 10 | candidate |
| 2.282717 d | 9602 | 0.548 | 5.165 | 23 | candidate |
| 2.426542 d | 9483 | 0.608 | 5.156 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1683 b subtracted; 64,576 points over 1459.45 d, white noise 329.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.63266 d | 204.1 | 1.9 | 6.024 | 32 | candidate |
| 11.14424 d | 123.7 | 1.32 | 5.806 | 79 | candidate |
| 1.918298 d | 91.75 | 0.405 | 5.68 | 0 |  (0 transits with data) |
| 0.9518402 d | 65.81 | 0.378 | 5.646 | 0 |  (0 transits with data) |
| 5.192128 d | 88.68 | 1.13 | 5.64 | 76 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

