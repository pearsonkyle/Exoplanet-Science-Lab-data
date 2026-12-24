# Kepler-232

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27686898 | 4 | 2 min | 67,819 | 2460368 to 2460584 |
| Kepler | kplr012366084 | 18 | 29 min, 59 s | 188,799 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 33.08 ppt. ZTF g: no period in 5 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 6 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-232 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 281 | folded (SNR 59.5) | — | 0.02934 +0.00051 −0.00061 | 87.77 +1.01 −0.76 | 0.399 +0.108 −0.168 | 10.24 +0.55 −0.56 | 3.143 +0.047 −0.040 | 861 +30 −35 | ok, 279 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 304 transits folded at one period: T0 2455695.28902 ± 0.00268, P 4.4312418 ± 0.0000282 d, 836 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.037 +0.139 −0.153 g/cm³, every a/R★ from it): Rp/R★ 0.02914 +0.00069 −0.00063, i 88.11 +1.08 −0.86°, b 0.336 +0.132 −0.187, a/R★ 10.25 +0.44 −0.53.

**Velocities:** no velocities.

![Kepler-232 b folded, Kepler](figures/Kepler-232_b_kepler_fold.svg)

## Kepler-232 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 34.4) | — | 0.03475 +0.00103 −0.00090 | 87.33 +0.17 −0.18 | 0.875 +0.015 −0.018 | 18.81 +0.91 −0.94 | 2.564 +0.070 −0.075 | 1207 +72 −62 | ok, 109 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 120 transits folded at one period: T0 2455695.12965 ± 0.00204, P 11.3793779 ± 0.0000551 d, 884 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.037 +0.139 −0.153 g/cm³, every a/R★ from it): Rp/R★ 0.03441 +0.00100 −0.00088, i 87.41 +0.15 −0.19°, b 0.869 +0.017 −0.017, a/R★ 19.22 +0.82 −1.00.

**Velocities:** no velocities.

![Kepler-232 c folded, Kepler](figures/Kepler-232_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-232 b, Kepler-232 c subtracted; 67,490 points over 216.64 d, white noise 33730 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.116461 d | 8719 | 0.673 | 5.919 | 44 | candidate |
| 9.036985 d | 15040 | 0.773 | 5.397 | 10 | candidate |
| 33.14465 d | 22040 | 1.68 | 5.357 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.175662 d | 6873 | 0.435 | 5.132 | 80 | candidate |
| 2.643559 d | 6544 | 0.923 | 4.841 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-232 b, Kepler-232 c subtracted; 188,325 points over 1459.45 d, white noise 517.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5893739 d | 57.52 | 1.67 | 8.286 | 2042 | threshold |
| 2.946854 d | 129.4 | 1 | 6.469 | 43 | alias |
| 1.178712 d | 60.36 | 1.74 | 6.261 | 1025 | alias |
| 1.768113 d | 65.44 | 1.77 | 5.64 | 694 | alias |
| 0.9822838 d | 51.4 | 1.29 | 5.065 | 812 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-232 b, Kepler-232 c subtracted; 255,855 points over 5619.82 d, white noise 520.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5893748 d | 56.2 | 1.72 | 8.213 | 2213 | threshold |
| 2.946859 d | 126 | 1.09 | 6.56 | 145 | alias |
| 1.178714 d | 59.52 | 1.74 | 6.173 | 1107 | alias |
| 1.76809 d | 55.93 | 2.33 | 5.523 | 757 | alias |
| 2.357501 d | 91.28 | 0.99 | 5.058 | 88 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

