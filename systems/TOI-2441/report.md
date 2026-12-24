# TOI-2441

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219175972 | 18 | 2 min, 30 min | 269,425 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 18 sectors; 5-95 % range 5.112 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2441 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | folded (SNR 21.4) | — | 0.05436 +0.00131 −0.00143 | 89.43 +0.25 −0.18 | 0.376 +0.096 −0.156 | 37.80 +1.49 −1.68 | 2.567 +0.052 −0.047 | 2955 +144 −154 | ok, 33 windows |

TESS: too shallow to time transit by transit; all 49 transits folded at one period: T0 2459688.96913 ± 0.00215, P 12.8901472 ± 0.0000353 d, 2770 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 2390 m/s, mass < 17.13 M Jup (95%), e held.

![TOI-2441 b folded, TESS](figures/TOI-2441_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2441 b, TOI-2441.02 subtracted; 268,106 points over 2720.54 d, white noise 5415 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.24383 d | 4669 | 8.1 | 7.376 | 1 |  (1 transit with data) |
| 35.37499 d | 1540 | 1.8 | 6.31 | 12 | alias (inconsistent depths: χ²/dof 5.7) |
| 53.04475 d | 1139 | 6.8 | 6.255 | 7 | candidate (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 15.9) |
| 34.8466 d | 806.9 | 5.17 | 5.561 | 12 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 50, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (438 and 1442 ppm): an eclipsing binary at 69.6932 d?) |
| 79.33942 d | 997.9 | 8.01 | 5.552 | 6 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 22, 7.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

