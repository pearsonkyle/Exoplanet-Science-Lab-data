# Kepler-395

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008890150 | 24 | 29 min, 59 s | 552,148 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no light curve. ZTF g: no period in 8 seasons, rms beyond its errors 13.09 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 4.413 mmag (an upper bound).

## Kepler-395 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 166 | folded (SNR 9.43) | — | 0.01898 +0.00121 −0.00127 | 88.07 +0.20 −0.18 | 0.724 +0.049 −0.063 | 21.49 +0.87 −0.78 | 1.796 +0.127 −0.110 | 360 +47 −47 | ok, 165 windows |

Kepler: too shallow to time transit by transit; all 180 transits folded at one period: T0 2455695.78323 ± 0.00195, P 7.0542710 ± 0.0000326 d, 294 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.795 +0.415 −0.372 g/cm³, every a/R★ from it): Rp/R★ 0.01724 +0.00241 −0.00186, i 88.82 +0.77 −0.69°, b 0.443 +0.249 −0.286, a/R★ 21.53 +0.76 −0.73.

**Velocities:** no velocities.

![Kepler-395 b folded, Kepler](figures/Kepler-395_b_kepler_fold.svg)

## Kepler-395 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 35 | folded (SNR 7.9) | — | 0.01856 +0.00123 −0.00112 | 89.75 +0.16 −0.15 | 0.280 +0.150 −0.173 | 62.40 +2.13 −2.11 | 4.166 +0.173 −0.205 | 345 +47 −40 | ok, 35 windows |

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455677.00364 ± 0.00542, P 34.9898144 ± 0.00045 d, 319 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.795 +0.415 −0.372 g/cm³, every a/R★ from it): Rp/R★ 0.01878 +0.00110 −0.00122, i 89.75 +0.17 −0.16°, b 0.279 +0.163 −0.180, a/R★ 62.63 +2.20 −2.12.

**Velocities:** no velocities.

![Kepler-395 c folded, Kepler](figures/Kepler-395_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-395 b, Kepler-395 c subtracted; 550,585 points over 1459.46 d, white noise 670.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.07053 d | 464.6 | 3.74 | 6.707 | 13 | alias |
| 49.27484 d | 345.3 | 3.42 | 6.11 | 22 | alias |
| 2.566956 d | 254.6 | 0.344 | 5.892 | 137 | candidate |
| 3.927058 d | 264.8 | 0.43 | 5.516 | 87 | alias |
| 4.153581 d | 206.9 | 0.735 | 5.464 | 81 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

