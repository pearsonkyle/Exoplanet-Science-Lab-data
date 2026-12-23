# TOI-7391

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258776466 | 40 | 2 min, 3 min | 581,199 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 40 sectors; 5-95 % range 4.859 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 13.54 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 5.301 mmag (an upper bound).

## TOI-7391 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 114 | folded (SNR 15.7) | — | 0.03439 +0.00109 −0.00113 | 89.26 +0.38 −0.28 | 0.365 +0.116 −0.178 | 28.43 +1.43 −1.56 | 1.926 +0.035 −0.036 | 1183 +77 −76 | ok, 114 windows |

TESS: too shallow to time transit by transit; all 150 transits folded at one period: T0 2459671.62652 ± 0.00167, P 7.4108814 ± 0.0000216 d, 1120 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 5247 m/s, mass < 28.92 M Jup (95%), e held.

![TOI-7391 b folded, TESS](figures/TOI-7391_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-7391 b subtracted; 578,700 points over 1979.43 d, white noise 5076 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.63601 d | 1332 | 3.14 | 6.482 | 8 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 19, 4.7σ; another planet's transit or a gap's edge?)) |
| 65.95493 d | 1094 | 2.66 | 5.749 | 12 | candidate (inconsistent depths: χ²/dof 6.6) |
| 52.35789 d | 1021 | 1.86 | 5.674 | 18 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 6.5) |
| 39.31438 d | 1325 | 0.943 | 5.426 | 19 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 5.8) |
| 59.62532 d | 1186 | 1.8 | 5.404 | 14 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 30, 6.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

