# Kepler-596

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416267321 | 13 | 2 min | 200,672 | 2459391 to 2460584 |
| Kepler | kplr012600735 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 13 sectors; 5-95 % range 10.36 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 2.307 mmag (an upper bound).

## Kepler-596 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 65 | 59 | 10.5 | 0.02592 +0.00041 −0.00038 | 88.46 +0.16 −0.18 | 0.740 +0.037 −0.037 | 27.47 +1.52 −1.67 | 4.207 +0.061 −0.054 | 672 +21 −19 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 59 times over 3.9 yr; T0 2455725.612978 ± 0.000946, P 21.30019280 ± 4.7e-5 d; χ²ᵣ 1.075, scatter 11.89 min (median error 10.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): 21010 ± 8020 ms/yr (ΔBIC -3.298).

![O − C of Kepler-596 b](figures/Kepler-596_b_oc.svg)

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 49800 m/s, mass < 1192 M Jup (95%), e held.

![Kepler-596 b folded, Kepler](figures/Kepler-596_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-596 b subtracted; 199,581 points over 1193.68 d, white noise 10710 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.40837 d | 5894 | 7.56 | 7.599 | 3 | candidate (single event: one transit carries 78% of the SNR²) |
| 96.22061 d | 12950 | 6.73 | 7.13 | 1 |  (1 transit with data) |
| 70.6848 d | 4038 | 5.96 | 6.094 | 3 | alias (single event: one transit carries 93% of the SNR²) |
| 82.14136 d | 5098 | 2.4 | 5.825 | 3 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 5, -4.1σ; another planet's transit or a gap's edge?)) |
| 54.58851 d | 6345 | 1.27 | 5.415 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 16, 3.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-596 b subtracted; 64,576 points over 1459.45 d, white noise 225.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.079933 d | 46.69 | 2.63 | 6.255 | 219 | candidate |
| 12.15985 d | 49.44 | 3.97 | 5.816 | 112 | alias |
| 25.35705 d | 87.15 | 2.6 | 5.625 | 52 | candidate |
| 15.10691 d | 113.7 | 0.897 | 5.612 | 0 |  (0 transits with data) |
| 3.473925 d | 57.62 | 0.726 | 5.296 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-596 b subtracted; 264,185 points over 5619.82 d, white noise 238.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.32474 d | 118 | 2.45 | 5.309 | 31 | alias |
| 82.9977 d | 134.9 | 2.67 | 5.11 | 20 | alias |
| 44.43307 d | 104.9 | 2.16 | 4.688 | 36 | alias |
| 54.61199 d | 176.8 | 0.991 | 4.668 | 7 | alias |
| 72.73216 d | 133.7 | 1.84 | 4.483 | 24 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

