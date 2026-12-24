# Kepler-91

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352011875 | 11 | 2 min | 189,231 | 2458683 to 2460559 |
| Kepler | kplr008219268 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 2.914 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 6.948 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 18.93 mmag (an upper bound).

## Kepler-91 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | folded (SNR 10) | — | 0.02248 +0.00191 −0.00199 | 69.92 +1.50 −1.43 | 0.874 +0.027 −0.031 | 2.55 +0.12 −0.11 | 10.712 +0.775 −0.794 | 505 +89 −86 | ok, 22 windows |
| Kepler | 217 | folded (SNR 27.4) | — | 0.02072 +0.00065 −0.00059 | 70.28 +1.31 −1.31 | 0.862 +0.017 −0.019 | 2.55 +0.12 −0.11 | 10.984 +0.259 −0.229 | 429 +27 −24 | ok, 214 windows |

TESS: too shallow to time transit by transit; all 53 transits folded at one period: T0 2459623.20582 ± 0.01, P 6.2466911 ± 0.000116 d, 384 ppm in the fold.

Kepler: too shallow to time transit by transit; all 233 transits folded at one period: T0 2455687.75810 ± 0.00901, P 6.2466692 ± 0.000133 d, 309 ppm in the fold.

TESS fit: 22 of 44 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (47 velocities: Gaia RVS, 47): the sets are too coarse for this planet: K < 568.3 m/s, mass < 6.38 M Jup (95%), e held. The catalogue: K 70 m/s, 0.81 M Jup, e 0.0519.

![Kepler-91 b folded, TESS](figures/Kepler-91_b_tess_fold.svg)

![Kepler-91 b folded, Kepler](figures/Kepler-91_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-91 b subtracted; 188,474 points over 1875.85 d, white noise 2975 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.853261 d | 471.2 | 4.26 | 7.923 | 39 | unstable |
| 75.61856 d | 974.2 | 6.89 | 6.648 | 4 | candidate |
| 44.39725 d | 688.5 | 12.6 | 5.779 | 4 | candidate |
| 94.49761 d | 668.6 | 9.07 | 5.236 | 4 | alias |
| 98.63009 d | 535.7 | 17.6 | 5.076 | 3 | alias (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-91 b subtracted; 65,115 points over 1470.42 d, white noise 197.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.12596 d | 48.6 | 7.7 | 5.47 | 431 | residue (inconsistent depths: χ²/dof 1.3) |
| 2.894968 d | 63.88 | 3.81 | 5.407 | 465 | alias |
| 5.418801 d | 69.41 | 5.55 | 5.132 | 253 | unstable |
| 1.447003 d | 34.02 | 5.62 | 4.863 | 935 | alias |
| 0.8333246 d | 29.96 | 3.33 | 4.516 | 1624 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-91 b subtracted; 253,617 points over 5605.67 d, white noise 203.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.894947 d | 63.57 | 4.09 | 5.766 | 560 | alias |
| 6.25205 d | 67.25 | 7.78 | 5.553 | 257 | residue (one transit deviates (epoch 197, 3.6σ; another planet's transit or a gap's edge?)) |
| 5.418821 d | 70.01 | 5.78 | 5.487 | 306 | alias |
| 1.447032 d | 35.79 | 5.79 | 5.389 | 1128 | variability |
| 3.124991 d | 24.69 | 26 | 5.292 | 542 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

