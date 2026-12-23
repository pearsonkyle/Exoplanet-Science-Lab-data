# Kepler-1741

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137689252 | 7 | 2 min, 3 min | 108,165 | 2459391 to 2460559 |
| Kepler | kplr004061149 | 22 | 29 min, 59 s | 456,863 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 38.86 ppt. ZTF g: 10.75 d in 1 of 9 seasons (not reliable), rms beyond its errors 13.57 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 9.347 mmag (an upper bound).

## Kepler-1741 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 66 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 464 | folded (SNR 18.9) | — | 0.02264 +0.00096 −0.00098 | 87.49 +0.87 −0.68 | 0.678 +0.089 −0.171 | 15.56 +2.39 −1.84 | 1.043 +0.045 −0.049 | 513 +44 −44 | ok, 454 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 497 transits folded at one period: T0 2455694.05213 ± 0.00088, P 2.7575837 ± 0.00000576 d, 452 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1741 b folded, Kepler](figures/Kepler-1741_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1741 b subtracted; 107,826 points over 1168.55 d, white noise 45100 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9702365 d | 3744 | 2.74 | 8.361 | 189 | threshold |
| 1.295865 d | 4858 | 1.98 | 7.884 | 139 | threshold |
| 0.6467144 d | 3218 | 2.21 | 7.848 | 285 | threshold |
| 1.940472 d | 4223 | 2.67 | 6.583 | 95 | alias |
| 2.586587 d | 5224 | 2.29 | 6.507 | 70 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1741 b subtracted; 455,927 points over 1459.45 d, white noise 756.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6676717 d | 151.9 | 0.217 | 6.005 | 419 | alias |
| 2.614666 d | 111.4 | 1.38 | 5.592 | 409 | alias |
| 2.229964 d | 183.2 | 0.436 | 5.588 | 127 | candidate |
| 3.737382 d | 107.8 | 2.07 | 5.533 | 343 | alias |
| 1.733747 d | 182.4 | 0.327 | 5.419 | 159 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1741 b subtracted; 563,909 points over 5594.69 d, white noise 761.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.405425 d | 295.7 | 0.679 | 5.884 | 54 | candidate |
| 2.903507 d | 164.2 | 0.422 | 4.313 | 162 | alias |
| 0.9686142 d | 96.09 | 0.388 | 4.201 | 475 | alias |
| 2.262246 d | 126.1 | 0.518 | 4.16 | 203 | alias (one transit deviates (epoch 340, -4.0σ; another planet's transit or a gap's edge?)) |
| 1.940974 d | 52.82 | 1.96 | 3.66 | 750 |  |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

