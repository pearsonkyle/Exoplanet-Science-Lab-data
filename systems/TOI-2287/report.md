# TOI-2287

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 160077104 | 15 | 2 min | 243,349 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 15 sectors; 5-95 % range 0.5016 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2287 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | folded (SNR 12.8) | — | 0.01385 +0.00058 −0.00056 | 87.77 +0.24 −0.24 | 0.745 +0.038 −0.051 | 19.07 +1.03 −1.03 | 3.257 +0.168 −0.138 | 192 +16 −15 | ok, 28 windows |

TESS: too shallow to time transit by transit; all 45 transits folded at one period: T0 2459669.37797 ± 0.00282, P 11.8120151 ± 0.0000582 d, 155 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 90.79 m/s, mass < 1.17 M Jup (95%), e held.

![TOI-2287 b folded, TESS](figures/TOI-2287_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2287 b subtracted; 242,279 points over 1979.44 d, white noise 506.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.88699 d | 431 | 1.2 | 8.375 | 4 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 22, 5.5σ; another planet's transit or a gap's edge?)) |
| 89.70495 d | 453.1 | 1.32 | 8.325 | 4 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 18, 5.2σ; another planet's transit or a gap's edge?)) |
| 97.20571 d | 502.9 | 1.34 | 8.296 | 3 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 16, 4.6σ; another planet's transit or a gap's edge?)) |
| 58.32412 d | 338.4 | 1.86 | 7.814 | 4 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 27, 5.4σ; another planet's transit or a gap's edge?)) |
| 68.22039 d | 428.4 | 1.46 | 7.804 | 3 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 23, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

