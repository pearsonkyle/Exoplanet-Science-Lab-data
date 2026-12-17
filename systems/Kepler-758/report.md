# Kepler-758

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137968594 | 4 | 2 min | 72,477 | 2460313 to 2460559 |
| Kepler | kplr005880320 | 22 | 29 min, 59 s | 424,114 | 2454965 to 2456424 |

## Kepler-758 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 19.1) | — | 0.01402 +0.00043 −0.00043 | 88.71 +0.79 −0.58 | 0.345 +0.133 −0.202 | 15.28 +0.74 −0.79 | 5.774 +0.107 −0.150 | 197 +12 −12 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455699.79709 ± 0.00478, P 12.1097287 ± 0.000137 d, 195 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-758 b folded, Kepler](figures/Kepler-758_b_kepler_fold.svg)

## Kepler-758 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 1.57) | — | — | — | — | — | — | — | not run |
| Kepler | 248 | folded (SNR 14.3) | — | 0.01035 +0.00045 −0.00048 | 88.54 +1.01 −1.33 | 0.199 +0.177 −0.138 | 7.81 +0.37 −0.31 | 4.565 +0.210 −0.254 | 107 +9 −10 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 262 transits folded at one period: T0 2455693.91253 ± 0.00357, P 4.7579015 ± 0.0000403 d, 101 ppm in the fold.

Kepler fit: 124 of 247 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-758 c folded, Kepler](figures/Kepler-758_c_kepler_fold.svg)

## Kepler-758 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 11.6) | — | 0.01296 +0.00056 −0.00056 | 88.75 +0.47 −0.32 | 0.471 +0.098 −0.163 | 21.66 +1.30 −1.09 | 6.476 +0.240 −0.224 | 168 +15 −14 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455697.83101 ± 0.00575, P 20.4962947 ± 0.00028 d, 160 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-758 d folded, Kepler](figures/Kepler-758_d_kepler_fold.svg)

## Kepler-758 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 9.8) | — | 0.00964 +0.00046 −0.00050 | 88.62 +0.88 −0.93 | 0.281 +0.172 −0.174 | 11.61 +0.51 −0.58 | 5.186 +0.221 −0.276 | 93 +9 −9 | ok, 145 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 153 transits folded at one period: T0 2455693.01983 ± 0.0046, P 8.1936167 ± 0.0000894 d, 90.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-758 e folded, Kepler](figures/Kepler-758_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-758 b, Kepler-758 c, Kepler-758 d, Kepler-758 e subtracted; 72,060 points over 246.34 d, white noise 50240 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.516469 d | 20150 | 1.6 | 12.48 | 196 | threshold (secondary eclipse at phase 0.323, 95% of the transit's depth (SNR 12.0): a companion that bright is a star (eclipsing binary)) |
| 0.688626 d | 20050 | 1.62 | 10.85 | 149 | threshold (secondary eclipse at phase 0.505, 93% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |
| 0.860723 d | 20740 | 1.73 | 10.33 | 120 | threshold (secondary eclipse at phase 0.210, 86% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 1.032904 d | 19970 | 1.68 | 9.124 | 101 | threshold (secondary eclipse at phase 0.825, 92% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |
| 1.205059 d | 20910 | 1.55 | 8.375 | 85 | threshold (secondary eclipse at phase 0.152, 89% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-758 b, Kepler-758 c, Kepler-758 d, Kepler-758 e subtracted; 422,653 points over 1459.46 d, white noise 231.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.570955 d | 68.62 | 2.06 | 5.171 | 131 | alias |
| 2.723786 d | 65.87 | 0.564 | 5.056 | 94 | alias (one transit deviates (epoch 535, 11.0σ; another planet's transit or a gap's edge?)) |
| 2.852358 d | 53.11 | 0.874 | 4.978 | 91 | candidate |
| 18.26073 d | 89.34 | 2.26 | 4.909 | 66 | alias |
| 1.049016 d | 33.01 | 0.764 | 4.758 | 249 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

