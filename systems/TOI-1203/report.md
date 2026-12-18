# TOI-1203

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 23434737 | 7 | 2 min | 115,216 | 2458544 to 2461099 |

## TOI-1203 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | folded (SNR 8.78) | — | 0.01026 +0.00083 −0.00081 | 84.52 +0.33 −0.31 | 0.854 +0.022 −0.030 | 8.91 +0.33 −0.30 | 1.927 +0.148 −0.104 | 105 +18 −16 | ok, 34 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2459822.18175 ± 0.00221, P 4.1572848 ± 0.0000124 d, 101 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.791 +0.082 −0.078 g/cm³, every a/R★ from it): Rp/R★ 0.01004 +0.00072 −0.00074, i 84.53 +0.31 −0.29°, b 0.856 +0.022 −0.029, a/R★ 8.97 +0.30 −0.31.

**Velocities:** no posterior.

![TOI-1203 b folded, TESS](figures/TOI-1203_b_tess_fold.svg)

## TOI-1203.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 3.89 | 0.02305 +0.00030 −0.00036 | 89.18 +0.17 −0.15 | 0.428 +0.061 −0.079 | 29.99 +1.04 −1.04 | 6.058 +0.049 −0.046 | 531 +14 −16 | ok, 7 windows |

**All missions on one line:** 7 times over 6.9 yr; T0 2460108.733595 ± 0.002090, P 25.50264479 ± 6.0e-5 d; χ²ᵣ 4.304, scatter 6.244 min (median error 3.89 min). Flags: excess scatter.

![O − C of TOI-1203.01](figures/TOI-1203.01_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 0.791 +0.082 −0.078 g/cm³, every a/R★ from it): Rp/R★ 0.02303 +0.00031 −0.00034, i 89.21 +0.17 −0.15°, b 0.416 +0.062 −0.079, a/R★ 30.07 +1.00 −1.03.

**Transits and velocities in one fit** (195 velocities: ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 9; HARPS post-2015, 157; HARPS15 · DRS 3.3.6 · DACE, 29; left out as too coarse for this planet: Gaia RVS): K 1.68 +0.15 −0.15 m/s, mass 0.0225 +0.0021 −0.0020 M Jup (7.2 M⊕), e 0.035 +0.041 −0.025 (consistent with zero: under 0.108 at 95%). The catalogue: K 1.74 m/s, 0.02325154 M Jup, e 0.032. Also fitted as velocity signals: TOI-1203 e (K 4.7 m/s), TOI-1203 c (K 1.6 m/s), TOI-1203 b (K 1.6 m/s).

![TOI-1203.01 folded, TESS](figures/TOI-1203.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1203 b, TOI-1203.01 subtracted; 114,706 points over 2555.17 d, white noise 380.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.69729 d | 299.5 | 1.96 | 7.523 | 3 | candidate |
| 97.06505 d | 315.9 | 2.53 | 6.945 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 69.33218 d | 315.7 | 2.53 | 6.941 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 86.03395 d | 272.4 | 2.33 | 6.928 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 76.63 d | 306.5 | 2.99 | 6.923 | 2 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

