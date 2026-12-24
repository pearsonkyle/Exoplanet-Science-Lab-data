# Kepler-499

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271430916 | 4 | 2 min | 74,626 | 2460313 to 2460559 |
| Kepler | kplr008107225 | 18 | 29 min, 59 s | 227,618 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 13.33 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-499 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 69) | — | 0.02483 +0.00038 −0.00036 | 87.13 +0.22 −0.24 | 0.720 +0.030 −0.031 | 14.38 +0.58 −0.57 | 2.182 +0.037 −0.033 | 617 +19 −18 | ok, 223 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 241 transits folded at one period: T0 2455693.41434 ± 0.00178, P 5.6325317 ± 0.0000237 d, 571 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 43150 m/s, mass < 460 M Jup (95%), e held.

![Kepler-499 b folded, Kepler](figures/Kepler-499_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-499 b subtracted; 74,310 points over 246.344 d, white noise 13840 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.821192 d | 8082 | 0.248 | 6.148 | 21 | candidate |
| 18.87511 d | 4698 | 2.36 | 5.654 | 5 | candidate (single event: one transit carries 52% of the SNR²) |
| 11.45261 d | 3797 | 1.78 | 5.302 | 9 | candidate (single event: one transit carries 50% of the SNR²) |
| 3.768028 d | 1661 | 3.15 | 5.296 | 27 | alias |
| 3.035875 d | 2075 | 1.53 | 5.126 | 35 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-499 b subtracted; 227,105 points over 1459.45 d, white noise 226.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.12725 d | 106.6 | 0.959 | 6.09 | 10 | alias |
| 3.724518 d | 71.91 | 0.612 | 5.873 | 33 | alias |
| 0.9413152 d | 39.88 | 0.479 | 5.693 | 124 | alias |
| 0.590124 d | 40.58 | 0.284 | 5.622 | 198 | alias |
| 0.5459194 d | 33.89 | 0.356 | 5.465 | 216 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-499 b subtracted; 301,487 points over 5594.69 d, white noise 227.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.57955 d | 226.3 | 0.764 | 6.044 | 6 | alias |
| 27.78345 d | 88.24 | 2.82 | 5.901 | 53 | candidate |
| 68.84421 d | 151.4 | 2.57 | 5.81 | 20 | alias |
| 34.66867 d | 121.4 | 1.72 | 5.452 | 39 | alias |
| 30.17331 d | 124.7 | 1.33 | 5.149 | 32 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

