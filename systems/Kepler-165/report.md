# Kepler-165

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123129877 | 5 | 2 min | 78,562 | 2460313 to 2460559 |
| Kepler | kplr010577994 | 19 | 29 min, 59 s | 275,952 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 14.44 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-165 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.74) | — | — | — | — | — | — | — | not run |
| Kepler | 143 | folded (SNR 39.1) | — | 0.02434 +0.00048 −0.00057 | 88.80 +0.27 −0.24 | 0.443 +0.069 −0.091 | 21.11 +0.81 −0.79 | 2.738 +0.045 −0.043 | 593 +23 −27 | ok, 141 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 155 transits folded at one period: T0 2455696.89296 ± 0.00243, P 8.1808725 ± 0.0000471 d, 569 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.689 +0.348 −0.283 g/cm³, every a/R★ from it): Rp/R★ 0.02423 +0.00063 −0.00070, i 88.89 +0.38 −0.28°, b 0.410 +0.085 −0.128, a/R★ 21.19 +0.88 −0.77.

**Velocities:** no velocities.

![Kepler-165 b folded, Kepler](figures/Kepler-165_b_kepler_fold.svg)

## Kepler-165 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.94) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 37.1) | — | 0.02795 +0.00050 −0.00055 | 88.93 +0.12 −0.12 | 0.599 +0.042 −0.049 | 31.97 +1.16 −1.15 | 3.059 +0.049 −0.051 | 781 +28 −30 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455693.87868 ± 0.00256, P 15.3129504 ± 0.0000931 d, 718 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.689 +0.348 −0.283 g/cm³, every a/R★ from it): Rp/R★ 0.02777 +0.00057 −0.00058, i 88.96 +0.14 −0.12°, b 0.584 +0.047 −0.056, a/R★ 32.18 +1.33 −1.17.

**Velocities:** no velocities.

![Kepler-165 c folded, Kepler](figures/Kepler-165_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-165 b, Kepler-165 c subtracted; 78,094 points over 246.346 d, white noise 14690 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.584281 d | 4688 | 1.03 | 5.976 | 16 | candidate |
| 16.22336 d | 4687 | 2.3 | 5.551 | 7 | alias |
| 21.48239 d | 4155 | 3.37 | 5.286 | 6 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 4.4σ; another planet's transit or a gap's edge?)) |
| 2.769934 d | 1254 | 3.92 | 5.067 | 42 | candidate (one transit deviates (epoch 10, 6.1σ; another planet's transit or a gap's edge?)) |
| 9.548415 d | 3373 | 1.74 | 4.992 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-165 b, Kepler-165 c subtracted; 275,135 points over 1459.46 d, white noise 369.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.44348 d | 394.8 | 1.72 | 6.5 | 13 | candidate |
| 1.331944 d | 88.09 | 0.392 | 5.639 | 116 | alias |
| 4.652013 d | 92.35 | 1.11 | 5.364 | 93 | candidate |
| 2.392864 d | 89.21 | 0.61 | 5.353 | 64 | alias |
| 2.117037 d | 93.95 | 0.495 | 5.334 | 71 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-165 b, Kepler-165 c subtracted; 353,346 points over 5594.69 d, white noise 377.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.91514 d | 208.6 | 3.29 | 5.26 | 18 | alias |
| 26.65995 d | 152.2 | 2.3 | 5.183 | 45 | alias |
| 55.75246 d | 172.3 | 3.48 | 5 | 22 | alias |
| 54.25144 d | 142.3 | 3.44 | 4.4 | 25 | alias |
| 51.5144 d | 277 | 0.957 | 4.325 | 6 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

