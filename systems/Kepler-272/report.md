# Kepler-272

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268704766 | 5 | 2 min | 86,329 | 2460313 to 2460584 |
| Kepler | kplr010426656 | 16 | 29 min, 59 s | 155,152 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 17.42 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 3.181 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-272 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 359 | folded (SNR 21.6) | — | 0.01463 +0.00039 −0.00039 | 84.80 +0.64 −0.63 | 0.618 +0.047 −0.057 | 6.81 +0.28 −0.27 | 2.694 +0.077 −0.068 | 214 +12 −11 | ok, 358 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 389 transits folded at one period: T0 2455695.37316 ± 0.00236, P 2.9713701 ± 0.0000166 d, 184 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.696 +0.090 −0.077 g/cm³, every a/R★ from it): Rp/R★ 0.01488 +0.00081 −0.00085, i 85.15 +0.89 −0.78°, b 0.582 +0.077 −0.097, a/R★ 6.88 +0.28 −0.26.

**Velocities:** no velocities.

![Kepler-272 b folded, Kepler](figures/Kepler-272_b_kepler_fold.svg)

## Kepler-272 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 181 | folded (SNR 27.9) | — | 0.01806 +0.00040 −0.00042 | 87.27 +0.51 −0.42 | 0.524 +0.057 −0.082 | 10.98 +0.49 −0.41 | 3.686 +0.076 −0.066 | 326 +15 −15 | ok, 179 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 193 transits folded at one period: T0 2455695.80442 ± 0.00321, P 6.0572999 ± 0.0000461 d, 291 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.696 +0.090 −0.077 g/cm³, every a/R★ from it): Rp/R★ 0.01742 +0.00068 −0.00066, i 87.41 +0.53 −0.48°, b 0.499 +0.075 −0.087, a/R★ 11.05 +0.46 −0.42.

**Velocities:** no velocities.

![Kepler-272 c folded, Kepler](figures/Kepler-272_c_kepler_fold.svg)

## Kepler-272 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | folded (SNR 21) | — | 0.02127 +0.00063 −0.00062 | 87.02 +0.17 −0.17 | 0.841 +0.017 −0.018 | 16.19 +0.67 −0.61 | 2.989 +0.099 −0.089 | 452 +27 −26 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 108 transits folded at one period: T0 2455691.84537 ± 0.00253, P 10.9372623 ± 0.0000657 d, 340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.696 +0.090 −0.077 g/cm³, every a/R★ from it): Rp/R★ 0.02124 +0.00087 −0.00080, i 87.12 +0.18 −0.18°, b 0.823 +0.026 −0.026, a/R★ 16.39 +0.68 −0.63.

**Velocities:** no velocities.

![Kepler-272 d folded, Kepler](figures/Kepler-272_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-272 b, Kepler-272 c, Kepler-272 d subtracted; 85,883 points over 271.472 d, white noise 18180 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.56154 d | 9008 | 6.3 | 9.296 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 73.88849 d | 12100 | 4.87 | 8.93 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 53.71416 d | 6260 | 6.8 | 7.933 | 3 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 0, -3.9σ; another planet's transit or a gap's edge?)) |
| 74.32987 d | 11600 | 3.19 | 7.408 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 28.93743 d | 6013 | 3.56 | 6.505 | 4 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-272 b, Kepler-272 c, Kepler-272 d subtracted; 154,662 points over 1459.45 d, white noise 346.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.81417 d | 122.4 | 1.21 | 5.949 | 66 | alias |
| 4.639695 d | 76.56 | 1.58 | 5.507 | 222 | unstable |
| 16.86946 d | 170.2 | 1.09 | 5.201 | 16 | candidate |
| 89.52161 d | 261.6 | 1.95 | 4.689 | 12 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 11, 7.2σ; another planet's transit or a gap's edge?)) |
| 50.02216 d | 183 | 1.87 | 4.437 | 22 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-272 b, Kepler-272 c, Kepler-272 d subtracted; 240,596 points over 5619.82 d, white noise 352 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.69906 d | 176 | 3.16 | 5.011 | 19 | alias (one transit deviates (epoch 17, 5.0σ; another planet's transit or a gap's edge?)) |
| 45.85355 d | 221.8 | 1.44 | 4.918 | 27 | alias |
| 28.92097 d | 253.5 | 0.623 | 4.796 | 7 | alias |
| 26.24553 d | 166.8 | 1.41 | 4.716 | 37 | alias |
| 45.36831 d | 159 | 2.07 | 4.183 | 28 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

