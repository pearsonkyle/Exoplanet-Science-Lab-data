# WASP-48

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 284475976 | 20 | 30 min, 2 min | 265,108 | 2458683 to 2460584 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 20 sectors; 5-95 % range 2.061 ppt. ZTF: none (south of its sky, or too bright).

## WASP-48 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 202 | 200 | 1.32 | 0.09405 +0.00033 −0.00036 | 81.83 +0.24 −0.26 | 0.658 +0.012 −0.012 | 4.62 +0.05 −0.06 | 3.148 +0.012 −0.012 | 8846 +63 −67 | ok, 100 windows |

TESS fit: 100 of 200 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 200 times over 5.2 yr; T0 2459881.194346 ± 0.000067, P 2.14363733 ± 2.5e-7 d; χ²ᵣ 0.9853, scatter 1.584 min (median error 1.32 min). No flag.

No period stands out in the O − C.

Period change (not significant): -6.747 ± 29.2 ms/yr (ΔBIC 5.245).

![O − C of WASP-48 b](figures/WASP-48_b_oc.svg)

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 827.8 m/s, mass < 5.962 M Jup (95%), e held. The catalogue: K 136 m/s, 0.8 M Jup, e 0.

**Long baseline:** 225 times over 13.38 yr (literature 25, TESS 200): dP/dt -0.146 ± 5.07 ms/yr (ΔBIC 5.415). No flag; Q′★ above 4.3e+4 (95%) if the planet raises the tide.

![All published times of WASP-48 b](figures/WASP-48_b_baseline.svg)

![WASP-48 b folded, TESS](figures/WASP-48_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** WASP-48 b subtracted; 263,731 points over 1900.95 d, white noise 1908 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.72075 d | 1092 | 5.56 | 7.805 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 20, -3.0σ; another planet's transit or a gap's edge?)) |
| 58.78394 d | 487.4 | 5.67 | 7.425 | 9 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 21, 8.5σ; another planet's transit or a gap's edge?)) |
| 92.90197 d | 654.3 | 4.17 | 7.142 | 7 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 13, 7.8σ; another planet's transit or a gap's edge?)) |
| 38.83733 d | 471.3 | 4.58 | 6.607 | 11 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 32, 8.6σ; another planet's transit or a gap's edge?)) |
| 66.27841 d | 585 | 4.04 | 6.424 | 7 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 19, 7.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

