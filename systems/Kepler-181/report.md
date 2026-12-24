# Kepler-181

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27767452 | 6 | 2 min | 100,792 | 2460313 to 2460584 |
| Kepler | kplr011823054 | 19 | 29 min, 59 s | 201,200 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 15.01 ppt. ZTF g: 11.5 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 11 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-181 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 399 | folded (SNR 27) | — | 0.01628 +0.00046 −0.00048 | 87.34 +0.53 −0.46 | 0.504 +0.069 −0.087 | 10.91 +0.43 −0.42 | 1.942 +0.054 −0.053 | 265 +15 −16 | ok, 396 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 427 transits folded at one period: T0 2455694.53591 ± 0.00168, P 3.1378565 ± 0.0000125 d, 250 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.515 +0.328 −0.266 g/cm³, every a/R★ from it): Rp/R★ 0.01609 +0.00075 −0.00073, i 87.58 +0.98 −0.61°, b 0.462 +0.101 −0.179, a/R★ 10.94 +0.46 −0.40.

**Velocities:** no velocities.

![Kepler-181 b folded, Kepler](figures/Kepler-181_b_kepler_fold.svg)

## Kepler-181 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 288 | folded (SNR 58.7) | — | 0.02604 +0.00036 −0.00037 | 87.24 +0.28 −0.26 | 0.645 +0.035 −0.044 | 13.41 +0.53 −0.50 | 1.961 +0.032 −0.029 | 678 +19 −19 | ok, 286 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 312 transits folded at one period: T0 2455694.78119 ± 0.00171, P 4.3021362 ± 0.0000174 d, 636 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.515 +0.328 −0.266 g/cm³, every a/R★ from it): Rp/R★ 0.02600 +0.00051 −0.00054, i 87.29 +0.31 −0.26°, b 0.639 +0.039 −0.049, a/R★ 13.50 +0.56 −0.49.

**Velocities:** no velocities.

![Kepler-181 c folded, Kepler](figures/Kepler-181_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-181 b, Kepler-181 c subtracted; 100,259 points over 271.472 d, white noise 14990 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.902973 d | 3196 | 1.46 | 6.639 | 31 | candidate |
| 95.00426 d | 12860 | 1.37 | 6.454 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 8.479699 d | 5071 | 0.744 | 5.65 | 17 | candidate |
| 16.95951 d | 6513 | 0.735 | 5.58 | 10 | alias |
| 10.98858 d | 4895 | 0.882 | 4.837 | 12 | candidate (one transit deviates (epoch 6, 3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-181 b, Kepler-181 c subtracted; 200,517 points over 1459.46 d, white noise 327.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.19689 d | 342.9 | 1.23 | 6.397 | 12 | candidate |
| 44.71354 d | 237.1 | 1.66 | 6.367 | 29 | alias |
| 1.090773 d | 78.53 | 0.321 | 5.906 | 91 | alias |
| 17.83348 d | 156.9 | 1.27 | 5.703 | 41 | alias (one transit deviates (epoch 53, 5.1σ; another planet's transit or a gap's edge?)) |
| 2.273878 d | 115 | 0.278 | 5.537 | 43 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-181 b, Kepler-181 c subtracted; 300,880 points over 5619.82 d, white noise 333.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.91583 d | 191.2 | 2.41 | 6.174 | 31 | alias |
| 10.88779 d | 155.4 | 0.687 | 5.427 | 24 | candidate |
| 10.09327 d | 93.32 | 1.72 | 5.321 | 135 | alias |
| 5.155247 d | 88.72 | 0.84 | 4.965 | 48 | candidate |
| 26.25073 d | 151.4 | 1.28 | 4.569 | 35 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

