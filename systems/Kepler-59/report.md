# Kepler-59

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158393923 | 4 | 2 min | 63,798 | 2460313 to 2460559 |
| Kepler | kplr009821454 | 25 | 29 min, 59 s | 577,861 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 13.54 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.476 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 3.555 mmag (an upper bound).

## Kepler-59 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 9.47) | — | 0.00857 +0.00059 −0.00059 | 87.70 +0.48 −0.36 | 0.651 +0.078 −0.111 | 16.20 +0.89 −0.88 | 4.338 +0.339 −0.350 | 73 +11 −10 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455694.74888 ± 0.00492, P 11.8692484 ± 0.000139 d, 68.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.559 +0.109 −0.081 g/cm³, every a/R★ from it): Rp/R★ 0.00643 +0.00296 −0.00179, i 87.75 +1.60 −3.32°, b 0.630 +0.945 −0.450, a/R★ 16.09 +0.98 −0.82.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 45670 m/s, mass < 747.1 M Jup (95%), e held.

![Kepler-59 b folded, Kepler](figures/Kepler-59_b_kepler_fold.svg)

## Kepler-59 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 70 | folded (SNR 17.6) | — | 0.01408 +0.00056 −0.00050 | 88.00 +0.21 −0.22 | 0.746 +0.040 −0.045 | 21.31 +1.15 −1.10 | 4.442 +0.168 −0.206 | 198 +16 −14 | ok, 69 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455699.84138 ± 0.00301, P 17.9776564 ± 0.000128 d, 180 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.559 +0.109 −0.081 g/cm³, every a/R★ from it): Rp/R★ 0.01354 +0.00075 −0.00082, i 87.94 +0.25 −0.20°, b 0.763 +0.038 −0.060, a/R★ 21.22 +1.29 −1.08.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 53350 m/s, mass < 1118 M Jup (95%), e held.

![Kepler-59 c folded, Kepler](figures/Kepler-59_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-59 b, Kepler-59 c subtracted; 63,412 points over 246.343 d, white noise 11740 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.4657 d | 6385 | 1.49 | 7.382 | 6 | alias (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?)) |
| 26.74806 d | 4946 | 3.97 | 6.924 | 4 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 6, 3.7σ; another planet's transit or a gap's edge?)) |
| 23.5596 d | 5108 | 2.97 | 6.878 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 6.0σ; another planet's transit or a gap's edge?)) |
| 14.67446 d | 11170 | 1.11 | 6.867 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?)) |
| 39.64097 d | 7529 | 1.97 | 6.482 | 3 | candidate (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-59 b, Kepler-59 c subtracted; 576,077 points over 1459.46 d, white noise 209.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.66018 d | 149.9 | 1.19 | 6.699 | 24 | alias |
| 68.71031 d | 149.2 | 2.5 | 6.638 | 19 | alias |
| 32.81542 d | 85.55 | 2.93 | 5.806 | 39 | alias (one transit deviates (epoch 34, 5.9σ; another planet's transit or a gap's edge?)) |
| 4.019412 d | 71.3 | 0.525 | 5.745 | 89 | candidate |
| 7.165143 d | 66.75 | 0.999 | 5.493 | 58 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-59 b, Kepler-59 c subtracted; 639,755 points over 5594.69 d, white noise 211.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.74137 d | 282.9 | 0.761 | 6.017 | 5 | candidate |
| 33.33318 d | 145.3 | 0.817 | 5.152 | 15 | alias |
| 54.61524 d | 101.6 | 2.51 | 4.912 | 26 | alias (single event: one transit carries 55% of the SNR²) |
| 62.60671 d | 86.82 | 3.35 | 4.472 | 23 | alias |
| 59.68686 d | 114.8 | 1.54 | 4.283 | 25 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

