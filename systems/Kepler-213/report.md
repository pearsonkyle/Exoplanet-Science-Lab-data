# Kepler-213

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159521326 | 9 | 30 min, 10 min, 2 min | 86,011 | 2458711 to 2460559 |
| Kepler | kplr008557374 | 22 | 29 min, 59 s | 573,518 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.31 ppt. ZTF g: 7.704 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: 15.03 d in 1 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-213 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 92 | not recovered (fold SNR 1.59) | — | — | — | — | — | — | — | not run |
| Kepler | 451 | folded (SNR 36.2) | — | 0.01326 +0.00035 −0.00035 | 84.28 +0.44 −0.39 | 0.737 +0.025 −0.030 | 7.39 +0.29 −0.27 | 1.784 +0.038 −0.042 | 176 +9 −9 | ok, 229 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 492 transits folded at one period: T0 2455677.06068 ± 0.00153, P 2.4623422 ± 0.00000918 d, 159 ppm in the fold.

Kepler fit: 229 of 458 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.262 +0.150 −0.116 g/cm³, every a/R★ from it): Rp/R★ 0.01296 +0.00065 −0.00073, i 84.12 +0.44 −0.44°, b 0.756 +0.040 −0.041, a/R★ 7.39 +0.28 −0.23.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 5425 m/s, mass < 38.51 M Jup (95%), e held.

![Kepler-213 b folded, Kepler](figures/Kepler-213_b_kepler_fold.svg)

## Kepler-213 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 215 | folded (SNR 34.4) | — | 0.02261 +0.00164 −0.00132 | 85.22 +0.17 −0.18 | 0.965 +0.004 −0.004 | 11.56 +0.39 −0.38 | 1.084 +0.035 −0.032 | 511 +77 −58 | ok, 170 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 254 transits folded at one period: T0 2455676.41239 ± 0.00077, P 4.8229865 ± 0.00000902 d, 290 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.262 +0.150 −0.116 g/cm³, every a/R★ from it): Rp/R★ 0.02243 +0.00184 −0.00164, i 85.21 +0.18 −0.17°, b 0.967 +0.006 −0.006, a/R★ 11.58 +0.44 −0.37.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 8284 m/s, mass < 74.32 M Jup (95%), e held.

![Kepler-213 c folded, Kepler](figures/Kepler-213_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-213 b, Kepler-213 c subtracted; 85,538 points over 1847.82 d, white noise 5182 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.99617 d | 5701 | 2.06 | 7.592 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 87.18906 d | 4623 | 3.43 | 7.489 | 2 | alias (single event: one transit carries 81% of the SNR²) |
| 71.67944 d | 4528 | 2.25 | 7.485 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 63.63308 d | 4105 | 2.91 | 7.484 | 4 | candidate (single event: one transit carries 73% of the SNR²) |
| 81.13804 d | 5127 | 2.91 | 7.48 | 2 | alias (single event: one transit carries 80% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-213 b, Kepler-213 c subtracted; 571,866 points over 1426.42 d, white noise 160.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.95764 d | 96.73 | 0.961 | 5.777 | 18 | candidate |
| 7.259443 d | 47.32 | 1.12 | 5.155 | 81 | alias |
| 2.960359 d | 31.62 | 0.901 | 4.832 | 123 | alias (one transit deviates (epoch 405, -3.1σ; another planet's transit or a gap's edge?)) |
| 58.9033 d | 81.21 | 2.44 | 4.789 | 22 | alias |
| 71.23952 d | 95.02 | 2.2 | 4.507 | 16 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-213 b, Kepler-213 c subtracted; 657,628 points over 5594.69 d, white noise 776.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.07781 d | 139 | 2.1 | 5.903 | 15 | candidate (one transit deviates (epoch 14, 3.5σ; another planet's transit or a gap's edge?)) |
| 14.70382 d | 56.58 | 2.04 | 5.854 | 96 | alias |
| 27.73861 d | 66.22 | 1.89 | 4.888 | 51 | candidate |
| 71.23936 d | 98.19 | 2.2 | 4.638 | 19 | alias (single event: one transit carries 57% of the SNR²) |
| 41.72882 d | 73.56 | 1.7 | 4.139 | 33 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

