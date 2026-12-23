# TOI-707

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 167342439 | 37 | 2 min | 602,782 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 37 sectors; 5-95 % range 0.9397 ppt. ZTF: none (south of its sky, or too bright).

## TOI-707 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 10 | 14.4 | 0.02510 +0.00057 −0.00063 | 89.61 +0.10 −0.08 | 0.411 +0.069 −0.093 | 61.12 +2.25 −2.28 | 6.197 +0.092 −0.078 | 630 +29 −31 | ok, 10 windows |

**All missions on one line:** 10 times over 7.1 yr; T0 2459454.309780 ± 0.002590, P 52.79915564 ± 1.9e-4 d; χ²ᵣ 0.5173, scatter 9.637 min (median error 14.4 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1695 ± 14300 ms/yr (ΔBIC 2.289).

![O − C of TOI-707 b](figures/TOI-707_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 29; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 2.292 m/s, mass < 0.03984 M Jup (95%), e 0.204 +0.204 −0.142 (consistent with zero: under 0.552 at 95%).

![TOI-707 b folded, TESS](figures/TOI-707_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-707 b, TOI-707.02 subtracted; 600,195 points over 2720.54 d, white noise 1037 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.71254 d | 694.2 | 0.919 | 7.464 | 6 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 26, 9.1σ; another planet's transit or a gap's edge?)) |
| 72.58973 d | 302.3 | 2.02 | 6.715 | 11 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 35, 6.2σ; another planet's transit or a gap's edge?)) |
| 88.53139 d | 403.6 | 1.15 | 6.612 | 11 | candidate |
| 77.74319 d | 556.2 | 0.887 | 6.433 | 8 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 32, 9.5σ; another planet's transit or a gap's edge?)) |
| 87.56669 d | 378.1 | 1.31 | 5.611 | 8 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 29, 9.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

