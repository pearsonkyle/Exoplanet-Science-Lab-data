# Kepler-1322

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009092504 | 16 | 29 min | 63,169 | 2455003 to 2456424 |

## Kepler-1322 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1358 | folded (SNR 27.5) | — | 0.01590 +0.00049 −0.00049 | 85.70 +2.63 −2.40 | 0.322 +0.157 −0.193 | 4.24 +0.21 −0.22 | 1.675 +0.063 −0.057 | 253 +16 −15 | ok, 1353 windows |

Kepler: too shallow to time transit by transit; all 1449 transits folded at one period: T0 2455713.26982 ± 0.00141, P 0.9628702 ± 0.00000331 d, 248 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.522 +0.213 −0.199 g/cm³, every a/R★ from it): Rp/R★ 0.01647 +0.00069 −0.00058, i 86.58 +2.25 −2.70°, b 0.255 +0.179 −0.168, a/R★ 4.21 +0.19 −0.19.

**Velocities:** no velocities.

![Kepler-1322 b folded, Kepler](figures/Kepler-1322_b_kepler_fold.svg)

## Kepler-1322 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 200 | folded (SNR 14.3) | — | 0.02069 +0.00094 −0.00092 | 86.80 +0.27 −0.28 | 0.840 +0.028 −0.035 | 15.00 +0.89 −0.83 | 1.910 +0.120 −0.103 | 428 +40 −37 | ok, 198 windows |

Kepler: too shallow to time transit by transit; all 218 transits folded at one period: T0 2455711.87090 ± 0.00151, P 6.4600526 ± 0.0000238 d, 328 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.522 +0.213 −0.199 g/cm³, every a/R★ from it): Rp/R★ 0.02061 +0.00096 −0.00092, i 86.77 +0.22 −0.23°, b 0.843 +0.026 −0.031, a/R★ 14.97 +0.67 −0.68.

**Velocities:** no velocities.

![Kepler-1322 c folded, Kepler](figures/Kepler-1322_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1322 b, Kepler-1322 c subtracted; 62,977 points over 1421.2 d, white noise 519.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.73882 d | 243.3 | 1.68 | 5.635 | 55 | candidate |
| 0.7002663 d | 77.13 | 0.414 | 5.048 | 0 |  (0 transits with data) |
| 0.618891 d | 76.59 | 0.354 | 4.921 | 0 |  (0 transits with data) |
| 3.24661 d | 78.07 | 1.61 | 4.697 | 395 | alias |
| 1.510133 d | 64.64 | 1.02 | 4.511 | 74 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

