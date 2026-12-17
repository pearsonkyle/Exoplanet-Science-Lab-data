# Kepler-366

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27914560 | 4 | 2 min | 67,808 | 2460368 to 2460584 |
| Kepler | kplr011308499 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-366 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 406 | folded (SNR 20) | — | 0.01244 +0.00076 −0.00050 | 86.84 +2.19 −3.09 | 0.428 +0.259 −0.285 | 7.70 +0.90 −1.42 | 2.944 +0.188 −0.104 | 155 +19 −12 | ok, 395 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 440 transits folded at one period: T0 2455694.01121 ± 0.00247, P 3.2819289 ± 0.0000193 d, 151 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-366 b folded, Kepler](figures/Kepler-366_b_kepler_fold.svg)

## Kepler-366 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 108 | folded (SNR 16.6) | — | 0.01455 +0.00075 −0.00061 | 88.55 +1.03 −1.28 | 0.457 +0.247 −0.310 | 18.16 +2.09 −3.43 | 4.748 +0.177 −0.151 | 212 +22 −17 | ok, 107 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455693.96687 ± 0.00419, P 12.5161121 ± 0.000125 d, 188 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-366 c folded, Kepler](figures/Kepler-366_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-366 b, Kepler-366 c subtracted; 67,483 points over 216.641 d, white noise 21310 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7738611 d | 2785 | 0.571 | 5.526 | 124 | candidate |
| 1.36018 d | 1501 | 2.99 | 5.166 | 70 | candidate |
| 2.630213 d | 5731 | 0.381 | 5.017 | 36 | alias |
| 2.251554 d | 3476 | 0.879 | 4.918 | 41 | candidate |
| 1.668032 d | 4217 | 0.386 | 4.682 | 57 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-366 b, Kepler-366 c subtracted; 64,548 points over 1459.45 d, white noise 325.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.116963 d | 66.05 | 1.48 | 5.582 | 307 | candidate |
| 1.998322 d | 69.65 | 0.539 | 5.13 | 0 |  (0 transits with data) |
| 2.530005 d | 59.47 | 0.913 | 5.093 | 0 |  (0 transits with data) |
| 1.804192 d | 57.91 | 0.668 | 4.99 | 0 |  (0 transits with data) |
| 0.8959032 d | 47.89 | 0.416 | 4.628 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

