# HIP 97166

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237222864 | 39 | 2 min | 619,107 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 39 sectors; 5-95 % range 0.71 ppt. ZTF: none (south of its sky, or too bright).

## HIP 97166 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 87 | 81 | 3.19 | 0.02983 +0.00038 −0.00037 | 87.26 +0.14 −0.13 | 0.804 +0.014 −0.015 | 23.57 +0.76 −0.69 | 1.597 +0.015 −0.014 | 890 +23 −22 | ok, 81 windows |

**All missions on one line:** 81 times over 5.4 yr; T0 2459627.943603 ± 0.000230, P 10.28889656 ± 3.8e-6 d; χ²ᵣ 0.9475, scatter 3.531 min (median error 3.19 min). No flag.

No period stands out in the O − C.

Period change (not significant): 903.8 ± 445 ms/yr (ΔBIC 0.2653).

![O − C of HIP 97166 b](figures/HIP_97166_b_oc.svg)

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 218.7 m/s, mass < 2.142 M Jup (95%), e held. The catalogue: K 6.18 m/s, 0.06009532 M Jup, e 0.29.

![HIP 97166 b folded, TESS](figures/HIP_97166_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HIP 97166 b subtracted; 616,320 points over 1979.43 d, white noise 663.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.23431 d | 102.9 | 3.77 | 6.153 | 18 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 5, 7.3σ; another planet's transit or a gap's edge?)) |
| 39.79283 d | 154.3 | 1.64 | 5.949 | 19 | candidate (single event: one transit carries 59% of the SNR²) |
| 93.70636 d | 182.2 | 2.37 | 5.8 | 9 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 10, 5.4σ; another planet's transit or a gap's edge?)) |
| 79.58572 d | 259.5 | 1.28 | 5.693 | 8 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, 4.9σ; another planet's transit or a gap's edge?)) |
| 75.17062 d | 96.54 | 4.78 | 5.668 | 14 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 8.2) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

