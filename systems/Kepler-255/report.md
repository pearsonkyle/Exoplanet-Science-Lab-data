# Kepler-255

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009415172 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-255 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 232 | folded (SNR 14.1) | — | 0.01584 +0.00094 −0.00085 | 87.94 +0.78 −0.50 | 0.528 +0.112 −0.185 | 14.73 +0.82 −0.72 | 2.582 +0.176 −0.206 | 251 +31 −26 | ok, 129 windows |

Kepler: too shallow to time transit by transit; all 255 transits folded at one period: T0 2455697.11053 ± 0.00204, P 5.7146582 ± 0.0000277 d, 230 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-255 b folded, Kepler](figures/Kepler-255_b_kepler_fold.svg)

## Kepler-255 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 132 | folded (SNR 44) | — | 0.02755 +0.00069 −0.00055 | 89.18 +0.45 −0.37 | 0.308 +0.119 −0.165 | 21.43 +0.80 −0.95 | 3.478 +0.044 −0.052 | 759 +38 −30 | ok, 130 windows |

Kepler: too shallow to time transit by transit; all 146 transits folded at one period: T0 2455690.97696 ± 0.00279, P 9.9460059 ± 0.0000658 d, 813 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-255 c folded, Kepler](figures/Kepler-255_c_kepler_fold.svg)

## Kepler-255 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1281 | folded (SNR 21.9) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 1369 transits folded at one period: T0 2455694.67277 ± 0.00139, P 1.0456244 ± 0.00000345 d, 184 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-255 b, Kepler-255 c, Kepler-255 d subtracted; 64,603 points over 1459.45 d, white noise 465.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.955971 d | 106.1 | 0.536 | 5.363 | 0 |  (0 transits with data) |
| 39.07159 d | 235.9 | 2.01 | 5.354 | 35 | candidate |
| 0.8515903 d | 87.19 | 0.311 | 5.13 | 0 |  (0 transits with data) |
| 0.977981 d | 68.1 | 0.59 | 5.111 | 0 |  (0 transits with data) |
| 1.53181 d | 67.34 | 0.808 | 4.708 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

