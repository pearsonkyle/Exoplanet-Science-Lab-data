# TOI-4405

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 177254988 | 42 | 30 min, 2 min | 516,929 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 42 sectors; 5-95 % range 3.299 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4405 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 161 | folded (SNR 25.8) | — | 0.03476 +0.00087 −0.00089 | 88.10 +0.27 −0.30 | 0.610 +0.059 −0.064 | 18.37 +0.98 −0.99 | 2.057 +0.048 −0.042 | 1208 +61 −61 | ok, 160 windows |

TESS: too shallow to time transit by transit; all 207 transits folded at one period: T0 2459685.07694 ± 0.0017, P 5.9214561 ± 0.0000128 d, 1120 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 2020 m/s, mass < 14.33 M Jup (95%), e held.

![TOI-4405 b folded, TESS](figures/TOI-4405_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4405 b, TOI-4405.02 subtracted; 514,551 points over 2720.49 d, white noise 3572 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.60082 d | 353.3 | 1.71 | 9.723 | 252 | threshold |
| 53.0152 d | 984.7 | 1.45 | 6.277 | 15 | candidate (one transit deviates (epoch 31, 4.6σ; another planet's transit or a gap's edge?)) |
| 10.80262 d | 350 | 1.57 | 5.345 | 85 | alias |
| 10.93459 d | 283 | 1.86 | 4.732 | 86 | alias |
| 19.37594 d | 687.4 | 0.529 | 4.683 | 37 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

