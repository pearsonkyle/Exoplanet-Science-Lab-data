# Kepler-1073

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138568416 | 4 | 2 min | 73,329 | 2460313 to 2460559 |
| Kepler | kplr003128552 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1073 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 32.9) | — | 0.02122 +0.00048 −0.00048 | 88.65 +0.54 −0.37 | 0.417 +0.093 −0.155 | 17.74 +0.89 −0.89 | 3.490 +0.073 −0.073 | 450 +20 −20 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455695.06630 ± 0.00302, P 8.6788811 ± 0.0000623 d, 428 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.455 +0.178 −0.178 g/cm³, every a/R★ from it): Rp/R★ 0.02118 +0.00046 −0.00044, i 88.78 +0.41 −0.38°, b 0.388 +0.094 −0.123, a/R★ 17.96 +0.70 −0.76 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-1073 b folded, Kepler](figures/Kepler-1073_b_kepler_fold.svg)

## Kepler-1073 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 267 | folded (SNR 21.1) | — | 0.01468 +0.00043 −0.00050 | 88.31 +1.00 −0.83 | 0.316 +0.132 −0.183 | 10.63 +0.42 −0.48 | 2.789 +0.084 −0.086 | 216 +13 −14 | ok, 266 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 289 transits folded at one period: T0 2455693.07346 ± 0.00252, P 4.0258442 ± 0.0000241 d, 207 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.455 +0.178 −0.178 g/cm³, every a/R★ from it): Rp/R★ 0.01408 +0.00059 −0.00060, i 88.30 +1.05 −0.88°, b 0.317 +0.149 −0.191, a/R★ 10.76 +0.42 −0.46 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-1073 c folded, Kepler](figures/Kepler-1073_c_kepler_fold.svg)

## Kepler-1073 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | part by part | — | 0.01338 +0.00606 −0.00754 | 83.59 +4.56 −4.99 | 0.874 +0.619 −0.625 | 7.64 +0.39 −0.34 | 1.292 +1.181 −1.292 | 179 +199 −145 | ok, 41 windows |
| Kepler | 429 | folded (SNR 16.9) | — | 0.01213 +0.00048 −0.00041 | 88.07 +1.29 −1.30 | 0.256 +0.163 −0.173 | 7.64 +0.30 −0.30 | 2.427 +0.103 −0.095 | 147 +12 −10 | ok, 421 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2460326.13869 ± null, P 2.5168095 ± 0.00119 d, 3000 ppm in the fold.

Kepler: too shallow to time transit by transit; all 465 transits folded at one period: T0 2455695.52189 ± 0.00197, P 2.5047588 ± 0.0000117 d, 148 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.455 +0.178 −0.178 g/cm³, every a/R★ from it): Rp/R★ 0.01218 +0.00044 −0.00051, i 88.74 +0.73 −1.37°, b 0.174 +0.181 −0.101, a/R★ 7.84 +0.31 −0.33 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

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

