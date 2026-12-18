# LP 791-18

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 181804752 | 5 | 2 min | 80,849 | 2458544 to 2461099 |

## LP 791-18 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 121 | folded (SNR 16.9) | — | 0.05956 +0.00218 −0.00208 | 88.12 +0.80 −0.63 | 0.364 +0.107 −0.145 | 11.08 +0.43 −0.40 | 0.650 +0.016 −0.016 | 3548 +265 −244 | ok, 121 windows |

TESS: too shallow to time transit by transit; all 134 transits folded at one period: T0 2459821.45681 ± 0.000551, P 0.9479959 ± 7.08e-7 d, 3820 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 29.560 +2.790 −2.970 g/cm³, every a/R★ from it): Rp/R★ 0.06116 +0.00302 −0.00288, i 88.21 +0.95 −0.67°, b 0.349 +0.120 −0.178, a/R★ 11.20 +0.34 −0.39.

**Transits and velocities in one fit** (50 velocities: Gaia RVS, 40; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 10): the sets are too coarse for this planet: K < 7377 m/s, mass < 10.13 M Jup (95%), e held.

![LP 791-18 b folded, TESS](figures/LP_791-18_b_tess_fold.svg)

## LP 791-18 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 2.07 | 0.12599 +0.00270 −0.00284 | 89.23 +0.18 −0.15 | 0.453 +0.067 −0.094 | 33.65 +1.33 −1.14 | 1.167 +0.020 −0.020 | 15874 +687 −707 | ok, 22 windows |

**All missions on one line:** 22 times over 7.0 yr; T0 2459858.855585 ± 0.000301, P 4.98991179 ± 1.6e-6 d; χ²ᵣ 0.9724, scatter 2.308 min (median error 2.07 min). No flag.

No period stands out in the O − C.

Period change (not significant): -6.941 ± 147 ms/yr (ΔBIC 3.089).

![O − C of LP 791-18 c](figures/LP_791-18_c_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 29.560 +2.790 −2.970 g/cm³, every a/R★ from it): Rp/R★ 0.12530 +0.00268 −0.00249, i 89.26 +0.15 −0.14°, b 0.437 +0.067 −0.076, a/R★ 33.89 +1.04 −1.17.

**Transits and velocities in one fit** (50 velocities: Gaia RVS, 40; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 10): the sets are too coarse for this planet: K < 10680 m/s, mass < 27.22 M Jup (95%), e held.

![LP 791-18 c folded, TESS](figures/LP_791-18_c_tess_fold.svg)

## LP 791-18 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 8.4) | — | 0.05298 +0.00486 −0.00402 | 88.74 +0.89 −0.43 | 0.493 +0.166 −0.347 | 22.30 +0.74 −0.78 | 0.873 +0.106 −0.095 | 2807 +538 −409 | ok, 39 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2459821.22718 ± 0.000908, P 2.7534501 ± 0.00000339 d, 3100 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 29.560 +2.790 −2.970 g/cm³, every a/R★ from it): Rp/R★ 0.05276 +0.00474 −0.00394, i 88.81 +0.74 −0.41°, b 0.473 +0.162 −0.295, a/R★ 22.80 +0.70 −0.79.

**Transits and velocities in one fit** (50 velocities: Gaia RVS, 40; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 10): the sets are too coarse for this planet: K < 13580 m/s, mass < 28.67 M Jup (95%), e held.

![LP 791-18 d folded, TESS](figures/LP_791-18_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LP 791-18 b, LP 791-18 c, LP 791-18 d subtracted; 80,533 points over 2554.62 d, white noise 8702 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 7.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.16538 d | 4944 | 2.82 | 7.431 | 3 | candidate |
| 56.33076 d | 4943 | 2.82 | 7.431 | 3 | alias |
| 34.66528 d | 3938 | 3.33 | 7.223 | 4 | candidate (odd/even depths differ by 3.1σ (5779 and 2404 ppm): an eclipsing binary at 69.3306 d?) |
| 52.00042 d | 4431 | 4.67 | 6.807 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 42.91885 d | 6321 | 1.22 | 6.731 | 3 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

