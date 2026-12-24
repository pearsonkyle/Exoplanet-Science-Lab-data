# WASP-194

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 400432230 | 19 | 30 min, 2 min | 238,738 | 2458683 to 2460584 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 15 sectors; 5-95 % range 3.186 ppt. ZTF: none (south of its sky, or too bright).

## WASP-194 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 135 | 133 | 2.19 | 0.10029 +0.00065 −0.00074 | 83.31 +0.19 −0.19 | 0.840 +0.010 −0.010 | 7.22 +0.13 −0.12 | 2.414 +0.017 −0.016 | 10059 +131 −149 | ok, 133 windows |

**All missions on one line:** 133 times over 5.2 yr; T0 2459890.709100 ± 0.000159, P 3.18339089 ± 8.9e-7 d; χ²ᵣ 1.372, scatter 2.942 min (median error 2.19 min). No flag.

No period stands out in the O − C.

Period change (not significant): -140.5 ± 94.6 ms/yr (ΔBIC 1.864).

![O − C of WASP-194 b](figures/WASP-194_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 1171 m/s, mass < 10.05 M Jup (95%), e held. The catalogue: K 135.9 m/s, 1.174 M Jup, e 0.

![WASP-194 b folded, TESS](figures/WASP-194_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** WASP-194 b subtracted; 237,501 points over 1900.97 d, white noise 2898 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.98209 d | 963.3 | 6.28 | 6.979 | 4 | candidate |
| 48.282 d | 506.3 | 5.27 | 5.375 | 11 | alias |
| 60.55437 d | 829.9 | 4.52 | 5.312 | 5 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 19, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (2164 and 636 ppm): an eclipsing binary at 121.1087 d?) |
| 15.96129 d | 405 | 2.96 | 5.157 | 28 | candidate (one transit deviates (epoch 74, 4.3σ; another planet's transit or a gap's edge?)) |
| 28.96338 d | 756.2 | 1.68 | 5.038 | 12 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

