# WASP-150

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 321668398 | 27 | 30 min, 2 min, 10 min | 320,886 | 2458683 to 2460636 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 27 sectors; 5-95 % range 2.386 ppt. ZTF: none (south of its sky, or too bright).

## WASP-150 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 99 | 95 | 3.73 | 0.06550 +0.00052 −0.00051 | 85.18 +0.18 −0.21 | 0.816 +0.012 −0.012 | 9.71 +0.23 −0.27 | 3.059 +0.029 −0.025 | 4290 +68 −66 | ok, 95 windows |

**All missions on one line:** 95 times over 5.3 yr; T0 2459802.311922 ± 0.000276, P 5.64421140 ± 2.8e-6 d; χ²ᵣ 1.088, scatter 4.668 min (median error 3.73 min). No flag.

No period stands out in the O − C.

Period change (not significant): 2.913 ± 325 ms/yr (ΔBIC 4.554).

![O − C of WASP-150 b](figures/WASP-150_b_oc.svg)

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the amplitude is not measured: K < 1601 m/s, mass < 16.39 M Jup (95%), e 0.139 +0.249 −0.097 (consistent with zero: under 0.564 at 95%).

![WASP-150 b folded, TESS](figures/WASP-150_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** WASP-150 b subtracted; 319,211 points over 1952.61 d, white noise 2372 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.11185 d | 621.2 | 4.9 | 5.701 | 5 | candidate (single event: one transit carries 60% of the SNR²) |
| 55.35958 d | 592.1 | 2.15 | 5.33 | 12 | alias |
| 40.33293 d | 313.4 | 7.24 | 5.224 | 12 | candidate (one transit deviates (epoch 6, 3.7σ; another planet's transit or a gap's edge?)) |
| 21.64834 d | 208.8 | 6.39 | 5.168 | 29 | alias |
| 56.86796 d | 311.1 | 7.51 | 5.069 | 11 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

