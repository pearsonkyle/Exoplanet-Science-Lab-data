# Kepler-1073

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138568416 | 4 | 2 min | 73,329 | 2460313 to 2460559 |
| Kepler | kplr003128552 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1073 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 32.8) | — | 0.02071 +0.00051 −0.00049 | 88.83 +0.60 −0.45 | 0.365 +0.116 −0.179 | 17.81 +0.84 −0.91 | 3.551 +0.060 −0.060 | 429 +21 −20 | ok, 123 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455695.06630 ± 0.00302, P 8.6788811 ± 0.0000623 d, 428 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1073 b folded, Kepler](figures/Kepler-1073_b_kepler_fold.svg)

## Kepler-1073 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 267 | folded (SNR 20.9) | — | 0.01418 +0.00041 −0.00044 | 88.72 +0.88 −0.89 | 0.235 +0.147 −0.162 | 10.50 +0.34 −0.39 | 2.878 +0.068 −0.080 | 201 +12 −12 | ok, 254 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 289 transits folded at one period: T0 2455693.06986 ± 0.00234, P 4.0258392 ± 0.0000223 d, 213 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1073 c folded, Kepler](figures/Kepler-1073_c_kepler_fold.svg)

## Kepler-1073 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | part by part | — | 0.01255 +0.00565 −0.00657 | 82.36 +5.10 −4.38 | 1.010 +0.538 −0.673 | 7.55 +0.40 −0.35 | 0.000 +2.359 −0.000 | 158 +174 −122 | ok, 40 windows |
| Kepler | 429 | folded (SNR 16.6) | — | 0.01219 +0.00044 −0.00044 | 88.06 +1.24 −1.27 | 0.261 +0.158 −0.165 | 7.67 +0.30 −0.31 | 2.420 +0.104 −0.095 | 149 +11 −10 | ok, 421 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2460326.10857 ± null, P 2.4569376 ± 0.00728 d, 2990 ppm in the fold.

Kepler: too shallow to time transit by transit; all 465 transits folded at one period: T0 2455695.52189 ± 0.00202, P 2.5047560 ± 0.000012 d, 145 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1073 d folded, TESS](figures/Kepler-1073_d_tess_fold.svg)

![Kepler-1073 d folded, Kepler](figures/Kepler-1073_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1073 b, Kepler-1073 c, Kepler-1073 d subtracted; 72,085 points over 245.732 d, white noise 21120 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.252188 d | 5838 | 0.736 | 5.434 | 23 | unstable |
| 3.201036 d | 3992 | 1.05 | 5.168 | 31 | candidate |
| 1.549634 d | 3450 | 0.574 | 4.725 | 64 | candidate |
| 0.6401634 d | 1043 | 2.5 | 4.645 | 157 | candidate |
| 0.8476368 d | 2506 | 0.555 | 4.621 | 120 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1073 b, Kepler-1073 c, Kepler-1073 d subtracted; 51,666 points over 1459.45 d, white noise 352.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.130763 d | 115.7 | 2.62 | 9.225 | 177 | threshold |
| 3.065376 d | 66.6 | 2.44 | 7.234 | 353 | alias (odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (17 and 117 ppm): an eclipsing binary at 6.1308 d?) |
| 12.2616 d | 121.9 | 2.79 | 7.094 | 88 | alias |
| 24.52386 d | 126.5 | 4.36 | 6.473 | 44 | alias |
| 18.3924 d | 135.4 | 2.61 | 6.279 | 60 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

