# TOI-6000

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 259233660 | 39 | 2 min, 10 min, 3 min | 561,161 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 39 sectors; 5-95 % range 7.398 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 16.08 mmag (an upper bound). ZTF r: no period in 17 seasons, rms beyond its errors 8.479 mmag (an upper bound).

## TOI-6000 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1891 | folded (SNR 16.9) | — | 0.02617 +0.00166 −0.00150 | 87.30 +1.78 −2.35 | 0.217 +0.189 −0.143 | 4.62 +0.15 −0.14 | 0.744 +0.029 −0.042 | 685 +90 −76 | ok, 472 windows |

TESS: too shallow to time transit by transit; all 2219 transits folded at one period: T0 2459673.07989 ± 0.000663, P 0.4489573 ± 5.21e-7 d, 667 ppm in the fold.

TESS fit: 472 of 1888 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![TOI-6000 b folded, TESS](figures/TOI-6000_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-6000 b subtracted; 558,849 points over 1979.43 d, white noise 7024 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.36. Listed: 4.213428 d (774.3 ppm, SNR 9.238, 208 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.213428 d | 774.3 | 1.55 | 9.238 | 208 | threshold |
| 8.42684 d | 919.6 | 1.35 | 7.186 | 103 | alias |
| 9.935684 d | 1495 | 0.609 | 6.946 | 81 | candidate |
| 20.64896 d | 1135 | 1.22 | 5.472 | 44 | candidate |
| 36.52113 d | 1805 | 0.866 | 5.413 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

