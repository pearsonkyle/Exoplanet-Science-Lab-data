# LHS 1140

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 92226327 | 3 | 2 min | 42,973 | 2458386 to 2461291 |

## LHS 1140 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 1.71 | 0.07254 +0.00163 −0.00155 | 89.87 +0.08 −0.07 | 0.212 +0.106 −0.128 | 94.15 +1.48 −1.43 | 2.103 +0.036 −0.038 | 5263 +239 −222 | ok, 3 windows |

**All missions on one line:** 3 times over 7.9 yr; T0 2459315.207649 ± 0.000719, P 24.73724314 ± 1.6e-5 d; χ²ᵣ 0.2853, scatter 0.529 min (median error 1.71 min). No flag.

![O − C of LHS 1140 b](figures/LHS_1140_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 25.640 +1.020 −1.070 g/cm³, every a/R★ from it): Rp/R★ 0.07227 +0.00168 −0.00165, i 89.87 +0.08 −0.06°, b 0.213 +0.097 −0.130, a/R★ 93.95 +1.23 −1.32.

**Transits and velocities in one fit** (326 velocities: HARPS post-2015, 209; ESPRESSO18 SINGLEHR21 · DRS 3.3.10, 41; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 76; left out as too coarse for this planet: Gaia RVS, HARPS15 · DRS 3.3.6 · DACE): K 3.99 +0.34 −0.33 m/s, mass 0.0185 +0.0016 −0.0016 M Jup (5.9 M⊕), e 0.032 +0.030 −0.022 (consistent with zero: under 0.0836 at 95%). The catalogue: K 3.8 m/s, 0.01761957 M Jup, e 0.043. Also fitted as velocity signals: LHS 1140 c (K 2.2 m/s).

![LHS 1140 b folded, TESS](figures/LHS_1140_b_tess_fold.svg)

## LHS 1140 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | 13 | 3.7 | 0.05152 +0.00133 −0.00133 | 89.68 +0.21 −0.24 | 0.148 +0.109 −0.101 | 26.86 +0.39 −0.39 | 1.114 +0.017 −0.017 | 2654 +139 −135 | ok, 13 windows |

**All missions on one line:** 13 times over 7.9 yr; T0 2459167.549094 ± 0.000907, P 3.77793244 ± 3.8e-6 d; χ²ᵣ 1.93, scatter 5.779 min (median error 3.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -117.2 ± 276 ms/yr (ΔBIC 2.218).

![O − C of LHS 1140 c](figures/LHS_1140_c_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 25.640 +1.020 −1.070 g/cm³, every a/R★ from it): Rp/R★ 0.05111 +0.00133 −0.00123, i 89.71 +0.20 −0.23°, b 0.137 +0.105 −0.094, a/R★ 26.84 +0.35 −0.38.

**Transits and velocities in one fit** (321 velocities: HARPS post-2015, 205; ESPRESSO18 SINGLEHR21 · DRS 3.3.10, 40; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 76; left out as too coarse for this planet: Gaia RVS, HARPS15 · DRS 3.3.6 · DACE): K 2.24 +0.31 −0.32 m/s, mass 0.0055 +0.0008 −0.0008 M Jup (1.8 M⊕), e 0.039 +0.057 −0.028 (consistent with zero: under 0.149 at 95%). The catalogue: K 2.42 m/s, 0.00600953 M Jup, e 0.05. Also fitted as velocity signals: LHS 1140 b (K 4.0 m/s).

![LHS 1140 c folded, TESS](figures/LHS_1140_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LHS 1140 b, LHS 1140 c subtracted; 42,576 points over 2904.79 d, white noise 2190 ppm; periods 0.5 to 42.047 d; the periodogram's noise floor is SNR 5.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.45128 d | 2292 | 0.731 | 7.268 | 3 | candidate |
| 27.02736 d | 1138 | 2.57 | 7.02 | 3 | unstable (single event: one transit carries 66% of the SNR²) |
| 12.18995 d | 770.3 | 2.41 | 6.437 | 6 | candidate (single event: one transit carries 59% of the SNR²) |
| 10.69432 d | 754.1 | 2.39 | 6.343 | 6 | candidate (single event: one transit carries 60% of the SNR²) |
| 0.7682179 d | 686.3 | 0.192 | 5.794 | 77 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

