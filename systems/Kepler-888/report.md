# Kepler-888

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27531978 | 13 | 30 min, 10 min, 3 min, 2 min | 130,172 | 2458683 to 2460584 |
| Kepler | kplr011669125 | 17 | 29 min, 59 s | 115,439 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 5.126 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 5.858 mmag (an upper bound).

## Kepler-888 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.83) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 16 | 10.1 | 0.01824 +0.00031 −0.00034 | 89.74 +0.09 −0.07 | 0.357 +0.085 −0.124 | 79.60 +3.04 −2.82 | 6.458 +0.090 −0.069 | 333 +11 −12 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.83; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 3.7 yr; T0 2455657.854198 ± 0.003370, P 70.69803717 ± 6.3e-4 d; χ²ᵣ 4.237, scatter 47.38 min (median error 10.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -122600 ± 103000 ms/yr (ΔBIC -3.289).

![O − C of Kepler-888 b](figures/Kepler-888_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 8224 m/s, mass < 184 M Jup (95%), e held.

![Kepler-888 b folded, Kepler](figures/Kepler-888_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-888 b subtracted; 129,508 points over 1900.97 d, white noise 4521 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.87432 d | 12440 | 0.701 | 12.06 | 3 | unstable (single event: one transit carries 75% of the SNR²) |
| 71.9966 d | 13360 | 0.549 | 11.25 | 3 | residue (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 15, -4.0σ; another planet's transit or a gap's edge?)) |
| 86.29807 d | 15320 | 0.491 | 11.09 | 1 |  (1 transit with data) |
| 43.14898 d | 15270 | 0.452 | 10.94 | 2 | alias (single event: one transit carries 94% of the SNR²) |
| 62.32645 d | 12820 | 0.498 | 10.38 | 3 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 17, -3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-888 b subtracted; 115,117 points over 1470.42 d, white noise 115 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.21807 d | 44.92 | 1.49 | 6.311 | 106 | alias |
| 25.18692 d | 40.36 | 3.81 | 6.298 | 51 | alias (one transit deviates (epoch 39, 7.5σ; another planet's transit or a gap's edge?)) |
| 63.9924 d | 71.49 | 2.81 | 6.001 | 21 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 15, 6.9σ; another planet's transit or a gap's edge?)) |
| 4.225255 d | 36.01 | 0.725 | 5.941 | 9 | candidate |
| 6.353112 d | 52.05 | 0.535 | 5.923 | 5 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-888 b subtracted; 244,527 points over 5630.8 d, white noise 117.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.11064 d | 96.86 | 1.04 | 5.74 | 8 | residue |
| 64.74597 d | 86.43 | 1.8 | 5.636 | 26 | alias |
| 53.91392 d | 94.71 | 1.2 | 5.586 | 17 | candidate |
| 41.80669 d | 50.13 | 3.31 | 5.495 | 37 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 23, 7.9σ; another planet's transit or a gap's edge?)) |
| 55.82158 d | 57.85 | 2.94 | 5.308 | 28 | alias (inconsistent depths: χ²/dof 3.3) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

