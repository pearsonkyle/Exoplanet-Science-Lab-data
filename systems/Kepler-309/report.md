# Kepler-309

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273373488 | 4 | 2 min | 68,803 | 2460313 to 2460559 |
| Kepler | kplr010027323 | 14 | 29 min, 59 s | 104,484 | 2454965 to 2456424 |

## Kepler-309 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.66) | — | — | — | — | — | — | — | not run |
| Kepler | 171 | folded (SNR 22) | — | 0.01787 +0.00058 −0.00055 | 88.87 +0.58 −0.44 | 0.333 +0.111 −0.166 | 16.68 +0.57 −0.59 | 2.600 +0.078 −0.066 | 319 +21 −19 | ok, 173 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 193 transits folded at one period: T0 2455696.29348 ± 0.00223, P 5.9236575 ± 0.0000314 d, 317 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-309 b folded, Kepler](figures/Kepler-309_b_kepler_fold.svg)

## Kepler-309 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | folded (SNR 18.9) | — | 0.03572 +0.00148 −0.00146 | 89.56 +0.02 −0.02 | 0.872 +0.012 −0.014 | 113.88 +3.83 −3.73 | 3.953 +0.113 −0.114 | 1276 +108 −102 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455709.18740 ± 0.00302, P 105.3579662 ± 0.000754 d, 938 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-309 c folded, Kepler](figures/Kepler-309_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-309 b, Kepler-309 c subtracted; 68,423 points over 246.344 d, white noise 26180 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.504117 d | 12880 | 0.0982 | 5.833 | 59 | candidate |
| 2.710356 d | 3588 | 1.96 | 5.644 | 36 | candidate |
| 0.835933 d | 4584 | 0.331 | 5.175 | 112 | candidate |
| 0.9033978 d | 1780 | 2.15 | 5.083 | 106 | candidate |
| 1.737676 d | 8722 | 0.162 | 4.801 | 54 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-309 b, Kepler-309 c subtracted; 104,130 points over 1459.45 d, white noise 388.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.53122 d | 229.3 | 1.18 | 4.979 | 15 | alias |
| 53.39514 d | 241.4 | 1.32 | 4.404 | 17 | alias |
| 30.58824 d | 175.1 | 1.59 | 4.171 | 32 | candidate |
| 43.4684 d | 246.6 | 1.14 | 4.04 | 9 | candidate |
| 51.23451 d | 224 | 1.42 | 4.01 | 18 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

