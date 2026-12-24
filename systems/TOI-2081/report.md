# TOI-2081

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 321669174 | 27 | 2 min, 10 min | 386,032 | 2458683 to 2460636 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 27 sectors; 5-95 % range 2.66 ppt. ZTF r: no period in 1 seasons, rms beyond its errors 21.89 mmag (an upper bound).

## TOI-2081 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | folded (SNR 23) | — | 0.03364 +0.00081 −0.00081 | 89.43 +0.37 −0.29 | 0.315 +0.138 −0.198 | 31.30 +1.36 −1.70 | 2.522 +0.043 −0.051 | 1131 +55 −54 | ok, 58 windows |

TESS: too shallow to time transit by transit; all 81 transits folded at one period: T0 2459662.89892 ± 0.00221, P 10.5054362 ± 0.0000412 d, 1060 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 1228 m/s, mass < 9.268 M Jup (95%), e held.

![TOI-2081 b folded, TESS](figures/TOI-2081_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2081 b, TOI-2081.02 subtracted; 384,217 points over 1952.65 d, white noise 2613 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.7562 d | 956.9 | 1.77 | 6.573 | 8 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 5, 4.3σ; another planet's transit or a gap's edge?)) |
| 54.13118 d | 1581 | 0.509 | 6.3 | 9 | candidate |
| 70.89875 d | 880.7 | 2.68 | 5.887 | 5 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 4, 4.5σ; another planet's transit or a gap's edge?)) |
| 64.04892 d | 957.8 | 1.02 | 5.586 | 10 | candidate |
| 50.72525 d | 460.6 | 3.77 | 5.001 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

