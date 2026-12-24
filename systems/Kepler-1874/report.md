# Kepler-1874

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158219569 | 3 | 2 min | 47,155 | 2460480 to 2460559 |
| Kepler | kplr007877978 | 20 | 29 min, 59 s | 403,928 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 14.95 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1874 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | folded (SNR 17.6) | — | 0.02587 +0.00101 −0.00097 | 89.36 +0.05 −0.05 | 0.818 +0.029 −0.030 | 73.10 +3.64 −3.20 | 3.655 +0.158 −0.167 | 669 +53 −49 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 25 transits folded at one period: T0 2455715.02988 ± 0.00276, P 56.5734990 ± 0.000371 d, 530 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1874 b folded, Kepler](figures/Kepler-1874_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1874 b subtracted; 46,894 points over 79.3177 d, white noise 15850 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.86618 d | 7578 | 3.03 | 7.208 | 4 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 2, -3.3σ; another planet's transit or a gap's edge?)) |
| 37.92661 d | 12870 | 3.46 | 6.639 | 1 |  (1 transit with data) |
| 33.55725 d | 9107 | 4.98 | 6.456 | 1 |  (1 transit with data) |
| 13.91782 d | 4223 | 6.19 | 6.368 | 5 | candidate (single event: one transit carries 63% of the SNR²) |
| 16.71664 d | 7856 | 2.53 | 6.298 | 3 | candidate (single event: one transit carries 77% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1874 b subtracted; 402,850 points over 1459.39 d, white noise 329.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.10772 d | 195.3 | 1.76 | 6.735 | 43 | candidate (one transit deviates (epoch 34, 5.7σ; another planet's transit or a gap's edge?)) |
| 17.64601 d | 97.94 | 3.43 | 6.069 | 69 | alias |
| 35.28918 d | 180.6 | 1.69 | 5.683 | 36 | alias (one transit deviates (epoch 25, -3.4σ; another planet's transit or a gap's edge?)) |
| 46.42696 d | 136 | 3.7 | 5.545 | 27 | candidate |
| 9.849848 d | 87.04 | 1.96 | 5.458 | 125 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1874 b subtracted; 449,873 points over 5594.69 d, white noise 331.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.64567 d | 100.5 | 3.43 | 6.208 | 72 | alias |
| 35.29009 d | 174.6 | 1.83 | 5.689 | 39 | alias (one transit deviates (epoch 25, -3.9σ; another planet's transit or a gap's edge?)) |
| 47.33662 d | 161.5 | 2.79 | 5.686 | 30 | candidate |
| 46.42519 d | 137.5 | 3.56 | 5.453 | 28 | candidate |
| 45.75022 d | 141.2 | 3.26 | 5.292 | 28 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

