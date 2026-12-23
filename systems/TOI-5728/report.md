# TOI-5728

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219875976 | 38 | 2 min, 3 min | 572,376 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 38 sectors; 5-95 % range 3.862 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 16.31 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 6.174 mmag (an upper bound).

## TOI-5728 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 75 | folded (SNR 12.7) | — | 0.02963 +0.00114 −0.00117 | 89.79 +0.14 −0.20 | 0.137 +0.129 −0.095 | 37.72 +1.14 −0.92 | 2.362 +0.055 −0.072 | 878 +69 −68 | ok, 75 windows |

TESS: too shallow to time transit by transit; all 97 transits folded at one period: T0 2459673.87814 ± 0.00208, P 11.4976642 ± 0.0000418 d, 821 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 2368 m/s, mass < 14.08 M Jup (95%), e held.

![TOI-5728 b folded, TESS](figures/TOI-5728_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-5728 b subtracted; 570,077 points over 1979.43 d, white noise 4078 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.44354 d | 1931 | 0.613 | 6.045 | 12 | candidate (one transit deviates (epoch 12, 3.7σ; another planet's transit or a gap's edge?)) |
| 93.36774 d | 2045 | 0.85 | 5.771 | 7 | candidate (single event: one transit carries 54% of the SNR²) |
| 32.05426 d | 1184 | 0.583 | 5.327 | 26 | candidate |
| 32.6096 d | 1140 | 0.631 | 5.217 | 24 | candidate |
| 20.412 d | 601.5 | 1.1 | 4.565 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

