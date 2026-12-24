# HD 158259

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 188768068 | 21 | 2 min | 311,501 | 2458765 to 2460636 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 21 sectors; 5-95 % range 0.3011 ppt. ZTF: none (south of its sky, or too bright).

## HD 158259 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 201 | folded (SNR 34.3) | — | 0.00967 +0.00021 −0.00022 | 83.72 +0.67 −0.78 | 0.638 +0.044 −0.045 | 5.83 +0.26 −0.27 | 2.253 +0.028 −0.028 | 94 +4 −4 | ok, 101 windows |

TESS: too shallow to time transit by transit; all 261 transits folded at one period: T0 2459700.38645 ± 0.002, P 2.1779343 ± 0.00000808 d, 87.6 ppm in the fold.

TESS fit: 101 of 201 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 60.71 m/s, mass < 0.4191 M Jup (95%), e held. The catalogue: K 1.05103 m/s, 0.00698487 M Jup.

![HD 158259 b folded, TESS](figures/HD_158259_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 158259 b subtracted; 309,807 points over 1871.32 d, white noise 174.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.19686 d | 151.3 | 5 | 13.67 | 5 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 36.3; odd/even depths differ by 3.7σ; odd/even depths differ by 3.5σ (213 and 128 ppm): an eclipsing binary at 158.3937 d?) |
| 74.76324 d | 152.2 | 3.88 | 9.884 | 4 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 13, 7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 5.7σ (215 and 22 ppm): an eclipsing binary at 149.5265 d?) |
| 70.55844 d | 99.79 | 3.78 | 9.086 | 6 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 23.5; odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (22 and 177 ppm): an eclipsing binary at 141.1169 d?) |
| 91.31146 d | 146.7 | 4.15 | 8.771 | 3 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 10, 3.3σ; another planet's transit or a gap's edge?)) |
| 35.29095 d | 68.84 | 3.82 | 8.358 | 10 | threshold (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 17.8) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

