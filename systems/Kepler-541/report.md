# Kepler-541

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138569175 | 8 | 10 min, 2 min | 88,223 | 2459391 to 2460559 |
| Kepler | kplr003353050 | 19 | 29 min, 59 s | 266,385 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.318 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 3 d in 1 of 9 seasons (not reliable), rms beyond its errors 2.669 mmag (an upper bound).

## Kepler-541 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 46) | — | 0.01407 +0.00022 −0.00024 | 85.18 +0.96 −0.88 | 0.544 +0.065 −0.085 | 6.48 +0.35 −0.35 | 5.150 +0.056 −0.050 | 198 +6 −7 | ok, 210 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 235 transits folded at one period: T0 2455688.15515 ± 0.00456, P 5.0800552 ± 0.0000546 d, 186 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 3345 m/s, mass < 36.6 M Jup (95%), e held.

![Kepler-541 b folded, Kepler](figures/Kepler-541_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-541 b subtracted; 87,821 points over 1168.56 d, white noise 6092 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.22388 d | 69660 | 0.618 | 21.82 | 1 | threshold (1 transit with data) |
| 67.83243 d | 55700 | 0.509 | 20.31 | 1 | alias (1 transit with data) |
| 85.78366 d | 23870 | 0.509 | 13.28 | 1 |  (1 transit with data) |
| 89.47567 d | 22200 | 0.509 | 12.87 | 1 |  (1 transit with data) |
| 82.81121 d | 21260 | 0.509 | 12.49 | 2 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-541 b subtracted; 265,661 points over 1470.42 d, white noise 151.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.68936 d | 50.48 | 7.18 | 6.28 | 33 | alias |
| 1.080887 d | 26.67 | 0.755 | 5.869 | 140 | candidate |
| 6.766545 d | 17.02 | 10.5 | 5.642 | 162 | alias |
| 4.301744 d | 20.36 | 4.29 | 5.314 | 256 | alias |
| 2.387866 d | 19.43 | 2.67 | 5.297 | 450 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-541 b subtracted; 353,576 points over 5605.67 d, white noise 154.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.44019 d | 104 | 4.2 | 5.994 | 14 | candidate |
| 49.75507 d | 65.48 | 3.08 | 4.5 | 28 | alias |
| 92.21129 d | 86.3 | 3.2 | 4.437 | 17 | candidate |
| 34.41277 d | 47.21 | 4.27 | 4.409 | 38 | alias |
| 88.55721 d | 92.48 | 2.83 | 4.311 | 14 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

