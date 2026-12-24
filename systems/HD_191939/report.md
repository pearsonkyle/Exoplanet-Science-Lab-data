# HD 191939

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269701147 | 28 | 2 min | 441,135 | 2458711 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 28 sectors; 5-95 % range 0.4513 ppt. ZTF: none (south of its sky, or too bright).

## HD 191939 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 74 | 73 | 1.62 | 0.03419 +0.00022 −0.00024 | 88.01 +0.14 −0.14 | 0.626 +0.026 −0.029 | 18.08 +0.49 −0.50 | 3.083 +0.013 −0.012 | 1169 +15 −17 | ok, 73 windows |

**All missions on one line:** 73 times over 5.3 yr; T0 2459647.789499 ± 0.000155, P 8.88032036 ± 2.0e-6 d; χ²ᵣ 1.34, scatter 2.154 min (median error 1.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): 153.2 ± 269 ms/yr (ΔBIC 3.856).

![O − C of HD 191939 b](figures/HD_191939_b_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 1.433 +0.114 −0.123 g/cm³, every a/R★ from it): Rp/R★ 0.03438 +0.00030 −0.00034, i 88.03 +0.13 −0.15°, b 0.623 +0.029 −0.028, a/R★ 18.15 +0.47 −0.54.

**Velocities:** no velocities.

![HD 191939 b folded, TESS](figures/HD_191939_b_tess_fold.svg)

## HD 191939 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 23 | 2.22 | 0.03267 +0.00025 −0.00026 | 89.08 +0.07 −0.07 | 0.661 +0.026 −0.029 | 39.65 +1.29 −1.22 | 4.519 +0.024 −0.021 | 1067 +16 −17 | ok, 23 windows |

**All missions on one line:** 23 times over 5.2 yr; T0 2459697.780404 ± 0.001340, P 28.58029235 ± 5.6e-5 d; χ²ᵣ 16.16, scatter 8.829 min (median error 2.22 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1556.7 d, half-amplitude 11 ± 0.74 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.18e-7 (near the sampling: an alias is possible).

![O − C of HD 191939 c](figures/HD_191939_c_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 1.433 +0.114 −0.123 g/cm³, every a/R★ from it): Rp/R★ 0.03218 +0.00033 −0.00033, i 89.09 +0.06 −0.07°, b 0.627 +0.028 −0.028, a/R★ 39.56 +1.02 −1.17.

**Velocities:** no velocities.

![HD 191939 c folded, TESS](figures/HD_191939_c_tess_fold.svg)

## HD 191939 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 18 | 3.18 | 0.03076 +0.00029 −0.00030 | 89.39 +0.10 −0.08 | 0.500 +0.050 −0.064 | 47.02 +1.79 −1.60 | 5.568 +0.027 −0.026 | 946 +18 −18 | ok, 18 windows |

**All missions on one line:** 18 times over 5.3 yr; T0 2459740.698087 ± 0.003100, P 38.35125757 ± 1.7e-4 d; χ²ᵣ 31.1, scatter 18.2 min (median error 3.18 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1642.4 d, half-amplitude 23.1 ± 1.32 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000636 (near the sampling: an alias is possible).

![O − C of HD 191939 d](figures/HD_191939_d_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 1.433 +0.114 −0.123 g/cm³, every a/R★ from it): Rp/R★ 0.03078 +0.00036 −0.00035, i 89.42 +0.07 −0.07°, b 0.484 +0.045 −0.046, a/R★ 48.13 +1.23 −1.43.

**Velocities:** no velocities.

![HD 191939 d folded, TESS](figures/HD_191939_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 191939 b, HD 191939 c, HD 191939 d subtracted; 439,128 points over 1951.42 d, white noise 441.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.98803 d | 78.64 | 3.91 | 5.529 | 12 | candidate (single event: one transit carries 54% of the SNR²) |
| 36.98677 d | 102.6 | 1.07 | 4.835 | 20 | unstable |
| 69.05911 d | 132.6 | 1.12 | 4.759 | 11 | candidate |
| 70.43914 d | 79.57 | 3.25 | 4.621 | 10 | alias (one transit deviates (epoch 24, 3.9σ; another planet's transit or a gap's edge?)) |
| 79.48875 d | 81.26 | 3.63 | 4.586 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

