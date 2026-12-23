# Kepler-277

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120961424 | 8 | 30 min, 10 min, 2 min | 66,744 | 2458683 to 2460533 |
| Kepler | kplr003939150 | 23 | 29 min, 59 s | 491,253 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 6.44 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-277 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 72 | folded (SNR 38.3) | — | 0.01350 +0.00025 −0.00024 | 89.36 +0.44 −0.57 | 0.184 +0.150 −0.125 | 16.44 +0.37 −0.63 | 7.997 +0.120 −0.117 | 182 +7 −6 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455685.39329 ± 0.00698, P 17.3241783 ± 0.000285 d, 185 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.282 +0.036 −0.032 g/cm³, every a/R★ from it): Rp/R★ 0.01375 +0.00048 −0.00045, i 89.38 +0.45 −0.61°, b 0.181 +0.162 −0.130, a/R★ 16.47 +0.68 −0.65.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 7815 m/s, mass < 110.8 M Jup (95%), e held.

![Kepler-277 b folded, Kepler](figures/Kepler-277_b_kepler_fold.svg)

## Kepler-277 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.36) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 30.1) | — | 0.01579 +0.00041 −0.00037 | 88.48 +0.19 −0.19 | 0.690 +0.042 −0.050 | 25.98 +1.59 −1.45 | 7.245 +0.132 −0.135 | 249 +13 −12 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 40 transits folded at one period: T0 2455704.52857 ± 0.00625, P 33.0064810 ± 0.000486 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.282 +0.036 −0.032 g/cm³, every a/R★ from it): Rp/R★ 0.01590 +0.00042 −0.00043, i 88.40 +0.14 −0.13°, b 0.705 +0.032 −0.036, a/R★ 25.31 +1.04 −1.00.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 12940 m/s, mass < 259 M Jup (95%), e held.

![Kepler-277 c folded, Kepler](figures/Kepler-277_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-277 b, Kepler-277 c subtracted; 66,349 points over 1849.77 d, white noise 5236 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.72455 d | 4615 | 7.32 | 10.26 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 76.78097 d | 4592 | 7.32 | 10.21 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 74.46757 d | 4901 | 7.32 | 10.13 | 2 | candidate (single event: one transit carries 89% of the SNR²) |
| 69.57974 d | 4231 | 8.51 | 10.07 | 2 | candidate (single event: one transit carries 89% of the SNR²) |
| 53.74779 d | 3917 | 7.26 | 9.613 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 19, -3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-277 b, Kepler-277 c subtracted; 489,968 points over 1470.43 d, white noise 149.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.8177 d | 253.6 | 1.55 | 8.24 | 10 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 14, 11.1σ; another planet's transit or a gap's edge?)) |
| 64.52091 d | 139.9 | 2.26 | 7.497 | 18 | threshold (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 15, 8.1σ; another planet's transit or a gap's edge?)) |
| 8.530488 d | 36.13 | 2.19 | 5.4 | 143 | alias |
| 10.04266 d | 45.63 | 1.59 | 5.379 | 122 | alias |
| 4.848352 d | 28.69 | 1.97 | 5.36 | 249 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-277 b, Kepler-277 c subtracted; 556,499 points over 5579.6 d, white noise 156.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.10414 d | 43.88 | 6.59 | 5.292 | 36 | alias |
| 36.4174 d | 46.22 | 4.9 | 4.872 | 37 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 12, 8.0σ; another planet's transit or a gap's edge?)) |
| 13.56592 d | 58.75 | 1.14 | 4.807 | 54 | alias |
| 35.82828 d | 51.33 | 3.56 | 4.698 | 39 | alias |
| 38.317 d | 53.49 | 2.94 | 4.197 | 35 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

