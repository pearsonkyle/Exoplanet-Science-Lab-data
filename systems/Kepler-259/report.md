# Kepler-259

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158664318 | 2 | 2 min | 30,482 | 2460480 to 2460559 |
| Kepler | kplr009823457 | 20 | 29 min, 59 s | 274,620 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 31.43 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 2.763 mmag (an upper bound). ZTF r: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-259 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 152 | folded (SNR 51.2) | — | 0.02622 +0.00060 −0.00069 | 88.44 +0.42 −0.29 | 0.504 +0.066 −0.115 | 18.51 +1.13 −0.84 | 2.998 +0.059 −0.057 | 688 +32 −35 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455697.32068 ± 0.0025, P 8.1152877 ± 0.0000481 d, 695 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.903 +0.291 −0.243 g/cm³, every a/R★ from it): Rp/R★ 0.02596 +0.00062 −0.00062, i 88.48 +0.35 −0.28°, b 0.500 +0.070 −0.093, a/R★ 18.78 +0.91 −0.84.

**Velocities:** no velocities.

![Kepler-259 b folded, Kepler](figures/Kepler-259_b_kepler_fold.svg)

## Kepler-259 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 30 | 14.1 | 0.02864 +0.00062 −0.00065 | 89.39 +0.11 −0.09 | 0.540 +0.055 −0.081 | 50.86 +2.58 −2.14 | 4.855 +0.097 −0.088 | 820 +36 −37 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 30 times over 3.9 yr; T0 2455634.947556 ± 0.001730, P 36.92505033 ± 1.4e-4 d; χ²ᵣ 0.9808, scatter 15.86 min (median error 14.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): 16240 ± 24400 ms/yr (ΔBIC 2.96).

![O − C of Kepler-259 c](figures/Kepler-259_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.903 +0.291 −0.243 g/cm³, every a/R★ from it): Rp/R★ 0.02833 +0.00070 −0.00068, i 89.44 +0.12 −0.11°, b 0.507 +0.070 −0.088, a/R★ 51.57 +2.50 −2.30.

**Velocities:** no velocities.

![Kepler-259 c folded, Kepler](figures/Kepler-259_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-259 b, Kepler-259 c subtracted; 30,292 points over 79.318 d, white noise 39400 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.828154 d | 21980 | 0.479 | 6.185 | 6 | candidate |
| 0.5745942 d | 5264 | 0.619 | 5.695 | 73 | candidate |
| 1.147977 d | 9225 | 0.374 | 5.546 | 37 | candidate |
| 2.331343 d | 10230 | 0.617 | 5.544 | 18 | candidate |
| 1.372904 d | 7821 | 0.588 | 5.41 | 32 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-259 b, Kepler-259 c subtracted; 273,865 points over 1459.45 d, white noise 369.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.89823 d | 121.9 | 1.49 | 5.588 | 112 | candidate |
| 2.562326 d | 83.35 | 0.72 | 5.475 | 60 | candidate |
| 1.383747 d | 60.15 | 0.726 | 5.382 | 107 | alias |
| 1.174335 d | 78.58 | 0.354 | 5.352 | 128 | candidate |
| 6.553397 d | 91.99 | 1.37 | 5.245 | 154 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-259 b, Kepler-259 c subtracted; 304,252 points over 5594.69 d, white noise 371.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.596907 d | 66.53 | 1.31 | 4.956 | 245 | alias |
| 3.180054 d | 62.47 | 1.26 | 4.914 | 249 | alias |
| 2.392553 d | 77.84 | 0.579 | 4.732 | 80 | alias |
| 2.345169 d | 45.77 | 1.59 | 4.674 | 536 | alias |
| 0.553034 d | 33.45 | 0.664 | 4.532 | 347 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

