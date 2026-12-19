# Kepler-62

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164458488 | 11 | 30 min, 2 min | 170,784 | 2458683 to 2460559 |
| Kepler | kplr009002278 | 32 | 29 min, 59 s | 1,144,113 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 6.502 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-62 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 3.93) | — | — | — | — | — | — | — | not run |
| Kepler | 201 | folded (SNR 58.1) | — | 0.01898 +0.00029 −0.00031 | 88.45 +0.33 −0.24 | 0.456 +0.054 −0.082 | 16.87 +0.64 −0.55 | 2.359 +0.027 −0.021 | 360 +11 −12 | ok, 101 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455678.28046 ± 0.00205, P 5.7148875 ± 0.0000285 d, 342 ppm in the fold.

Kepler fit: 101 of 201 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.862 +0.201 −0.215 g/cm³, every a/R★ from it): Rp/R★ 0.01961 +0.00081 −0.00079, i 88.32 +0.28 −0.24°, b 0.500 +0.062 −0.078, a/R★ 17.03 +0.39 −0.44. Kepler-62 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 5490 m/s, mass < 38.87 M Jup (95%), e held.

![Kepler-62 b folded, Kepler](figures/Kepler-62_b_kepler_fold.svg)

## Kepler-62 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 93 | folded (SNR 7.74) | — | 0.00731 +0.00051 −0.00053 | 89.47 +0.37 −0.40 | 0.263 +0.198 −0.179 | 28.13 +0.88 −0.92 | 3.254 +0.169 −0.239 | 53 +8 −7 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 102 transits folded at one period: T0 2455676.82593 ± 0.00458, P 12.4417171 ± 0.000138 d, 52 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.862 +0.201 −0.215 g/cm³, every a/R★ from it): Rp/R★ 0.00692 +0.00324 −0.00268, i 87.12 +1.81 −1.97°, b 1.431 +0.981 −0.887, a/R★ 28.61 +0.66 −0.73. Kepler-62 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 4352 m/s, mass < 40.13 M Jup (95%), e held.

![Kepler-62 c folded, Kepler](figures/Kepler-62_c_kepler_fold.svg)

## Kepler-62 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.22) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | 62 | 4.21 | 0.02940 +0.00034 −0.00032 | 88.97 +0.08 −0.07 | 0.653 +0.026 −0.028 | 36.51 +1.19 −1.10 | 3.023 +0.027 −0.023 | 864 +20 −19 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.22; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 62 times over 3.8 yr; T0 2455740.374925 ± 0.000400, P 18.16404862 ± 1.9e-5 d; χ²ᵣ 1.444, scatter 6.117 min (median error 4.21 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1261 ± 3090 ms/yr (ΔBIC 3.887).

![O − C of Kepler-62 d](figures/Kepler-62_d_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.862 +0.201 −0.215 g/cm³, every a/R★ from it): Rp/R★ 0.02919 +0.00071 −0.00067, i 89.07 +0.07 −0.08°, b 0.596 +0.033 −0.034, a/R★ 36.82 +0.84 −0.95. Kepler-62 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 4428 m/s, mass < 47.41 M Jup (95%), e held.

![Kepler-62 d folded, Kepler](figures/Kepler-62_d_kepler_fold.svg)

## Kepler-62 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 10 | 10 | 7.43 | 0.02407 +0.00047 −0.00046 | 89.90 +0.06 −0.05 | 0.229 +0.107 −0.139 | 130.79 +3.07 −4.01 | 7.115 +0.105 −0.083 | 580 +23 −22 | ok, 10 windows |

**All missions on one line:** 10 times over 3.7 yr; T0 2455717.726221 ± 0.001490, P 122.38610324 ± 4.4e-4 d; χ²ᵣ 0.8939, scatter 6.398 min (median error 7.43 min). No flag.

No period stands out in the O − C.

Period change (not significant): -149700 ± 71700 ms/yr (ΔBIC -2.052).

![O − C of Kepler-62 e](figures/Kepler-62_e_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.862 +0.201 −0.215 g/cm³, every a/R★ from it): Rp/R★ 0.02414 +0.00049 −0.00050, i 89.92 +0.06 −0.05°, b 0.193 +0.111 −0.128, a/R★ 131.36 +3.00 −3.37. Kepler-62 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 5517 m/s, mass < 115.9 M Jup (95%), e held.

![Kepler-62 e folded, Kepler](figures/Kepler-62_e_kepler_fold.svg)

## Kepler-62 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.54) | — | — | — | — | — | — | — | not run |
| Kepler | 2 | 2 | 11.8 | 0.02168 +0.00093 −0.00084 | 89.84 +0.02 −0.02 | 0.609 +0.042 −0.056 | 219.19 +7.71 −7.10 | 7.657 +0.234 −0.240 | 470 +41 −36 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.54; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.862 +0.201 −0.215 g/cm³, every a/R★ from it): Rp/R★ 0.02166 +0.00082 −0.00083, i 89.85 +0.01 −0.01°, b 0.597 +0.042 −0.046, a/R★ 221.11 +5.05 −5.68. Kepler-62 c: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 4985 m/s, mass < 142.6 M Jup (95%), e held.

![Kepler-62 f folded, Kepler](figures/Kepler-62_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-62 b, Kepler-62 c, Kepler-62 d, Kepler-62 e, Kepler-62 f subtracted; 170,073 points over 1875.84 d, white noise 6796 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.38793 d | 4166 | 2.6 | 6.322 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 93.44812 d | 5622 | 1.04 | 6.31 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 63.44524 d | 3285 | 1.58 | 6.115 | 4 | alias |
| 65.94356 d | 4205 | 1.71 | 5.759 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 59.12152 d | 4777 | 0.856 | 5.587 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-62 b, Kepler-62 c, Kepler-62 d, Kepler-62 e, Kepler-62 f subtracted; 1,140,877 points over 1426.42 d, white noise 780.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.61492 d | 170.3 | 2.99 | 7.728 | 10 | threshold (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 6.3) |
| 46.62335 d | 155.8 | 1.52 | 7.596 | 25 | threshold (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 15, 6.8σ; another planet's transit or a gap's edge?)) |
| 57.67013 d | 152.9 | 1.69 | 6.822 | 18 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 15, 6.3σ; another planet's transit or a gap's edge?)) |
| 71.68973 d | 148.9 | 1.82 | 6.787 | 18 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 10, 6.2σ; another planet's transit or a gap's edge?)) |
| 53.85702 d | 144.6 | 1.51 | 6.62 | 22 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 16, 8.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-62 b, Kepler-62 c, Kepler-62 d, Kepler-62 e, Kepler-62 f subtracted; 1,310,950 points over 5594.69 d, white noise 805.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.62327 d | 162.9 | 1.4 | 7.943 | 27 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 15, 7.1σ; another planet's transit or a gap's edge?)) |
| 57.67015 d | 155 | 1.69 | 7.2 | 22 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 15, 5.9σ; another planet's transit or a gap's edge?)) |
| 93.24542 d | 197.4 | 1.49 | 7.131 | 16 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 7, 5.8σ; another planet's transit or a gap's edge?)) |
| 71.68922 d | 142.2 | 1.98 | 7.074 | 24 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 10, 6.4σ; another planet's transit or a gap's edge?)) |
| 76.59288 d | 196.2 | 1.19 | 7.001 | 17 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 9, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

