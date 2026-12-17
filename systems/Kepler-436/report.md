# Kepler-436

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008463346 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-436 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 23 | folded (SNR 10) | — | 0.02964 +0.00166 −0.00159 | 89.59 +0.07 −0.06 | 0.628 +0.070 −0.088 | 88.46 +4.17 −3.32 | 4.509 +0.241 −0.253 | 878 +101 −92 | ok, 22 windows |

Kepler: too shallow to time transit by transit; all 23 transits folded at one period: T0 2455669.63489 ± 0.00405, P 64.0007364 ± 0.000616 d, 781 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-436 b folded, Kepler](figures/Kepler-436_b_kepler_fold.svg)

## Kepler-436 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 81 | folded (SNR 16.9) | — | 0.02794 +0.00106 −0.00106 | 89.38 +0.26 −0.21 | 0.394 +0.113 −0.161 | 36.49 +1.56 −1.53 | 3.322 +0.128 −0.102 | 781 +61 −58 | ok, 80 windows |

Kepler: too shallow to time transit by transit; all 87 transits folded at one period: T0 2455689.31961 ± 0.00274, P 16.7970332 ± 0.000109 d, 767 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-436 c folded, Kepler](figures/Kepler-436_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-436 b, Kepler-436 c subtracted; 64,589 points over 1459.45 d, white noise 911.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.43206 d | 936.1 | 1.5 | 6.505 | 16 | candidate |
| 4.420349 d | 405.1 | 0.416 | 6.38 | 0 |  (0 transits with data) |
| 5.799994 d | 386.5 | 0.537 | 6.052 | 0 |  (0 transits with data) |
| 12.04809 d | 378.9 | 0.951 | 5.432 | 0 |  (0 transits with data) |
| 2.210181 d | 221.2 | 0.497 | 5.386 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

