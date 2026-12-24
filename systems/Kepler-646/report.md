# Kepler-646

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159441621 | 10 | 30 min, 2 min | 147,646 | 2458683 to 2460559 |
| Kepler | kplr008361905 | 10 | 29 min, 59 s | 122,170 | 2455003 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 8.239 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 20.11 d in 1 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-646 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | folded (SNR 32.1) | — | 0.01868 +0.00044 −0.00049 | 89.21 +0.24 −0.18 | 0.436 +0.079 −0.120 | 31.55 +1.32 −1.27 | 3.541 +0.085 −0.076 | 349 +17 −18 | ok, 41 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455697.96919 ± 0.00306, P 15.8735296 ± 0.000121 d, 345 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 4938 m/s, mass < 58.83 M Jup (95%), e held.

![Kepler-646 b folded, Kepler](figures/Kepler-646_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-646 b subtracted; 147,026 points over 1875.84 d, white noise 8601 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.50519 d | 4256 | 2.32 | 6.714 | 4 | candidate |
| 66.93539 d | 2132 | 6.33 | 6.525 | 5 | candidate |
| 71.66441 d | 7128 | 1.24 | 6.48 | 2 | alias |
| 10.17961 d | 1743 | 2.16 | 6.199 | 22 | candidate |
| 65.52219 d | 6398 | 1.95 | 6.108 | 2 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-646 b subtracted; 121,779 points over 1388.15 d, white noise 165.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.99015 d | 123.6 | 1.81 | 4.888 | 13 | alias |
| 6.170617 d | 56.98 | 1.12 | 4.765 | 64 | alias |
| 85.72799 d | 131.7 | 2.48 | 4.739 | 8 | alias |
| 15.43601 d | 85.64 | 1.15 | 4.619 | 17 | alias |
| 4.363117 d | 59 | 0.643 | 4.442 | 15 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-646 b subtracted; 268,865 points over 5556.44 d, white noise 174.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.99017 d | 125.6 | 1.81 | 4.969 | 18 | alias |
| 48.59223 d | 148.4 | 1.43 | 4.805 | 14 | alias |
| 50.27135 d | 76.94 | 4.53 | 4.73 | 20 | alias |
| 59.61983 d | 113.6 | 2.81 | 4.668 | 14 | alias |
| 54.55786 d | 107.8 | 2.06 | 4.327 | 18 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

