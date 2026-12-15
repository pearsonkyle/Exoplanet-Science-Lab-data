# Kepler-1491

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009285265 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1491 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 81 | folded (SNR 8.49) | — | 0.01189 +0.00070 −0.00077 | 88.62 +0.79 −0.62 | 0.409 +0.145 −0.222 | 17.00 +1.10 −1.28 | 6.876 +0.268 −0.273 | 141 +17 −18 | ok, 81 windows |

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455696.06681 ± 0.00868, P 16.5860839 ± 0.000342 d, 129 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1491 b folded, Kepler](figures/Kepler-1491_b_kepler_fold.svg)

## Kepler-1491 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 20 | not recovered (fold SNR 4.83) | — | — | — | — | — | — | — | not run |

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.83; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1491 b, Kepler-1491 c subtracted; 64,572 points over 1459.45 d, white noise 460 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.166654 d | 190.7 | 0.455 | 5.715 | 0 |  (0 transits with data) |
| 1.999469 d | 118.5 | 0.403 | 5.351 | 0 |  (0 transits with data) |
| 14.92976 d | 200.7 | 1.02 | 5.323 | 10 | candidate |
| 8.219408 d | 159.8 | 0.906 | 5.278 | 0 |  (0 transits with data) |
| 3.620221 d | 103.7 | 0.919 | 5.227 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

