# Kepler-889

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26474039 | 12 | 30 min, 10 min, 3 min, 2 min | 137,322 | 2458683 to 2460584 |
| Kepler | kplr012159249 | 17 | 29 min, 59 s | 115,440 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 4.318 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 2.508 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 5.336 mmag (an upper bound).

## Kepler-889 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 80 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 330 | folded (SNR 21.3) | — | 0.00826 +0.00024 −0.00025 | 85.07 +0.58 −0.53 | 0.647 +0.045 −0.058 | 7.49 +0.30 −0.28 | 2.967 +0.122 −0.095 | 68 +4 −4 | ok, 342 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 369 transits folded at one period: T0 2455689.23928 ± 0.0025, P 3.7444634 ± 0.000022 d, 60.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 2248 m/s, mass < 18.74 M Jup (95%), e held.

![Kepler-889 b folded, Kepler](figures/Kepler-889_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-889 b subtracted; 136,575 points over 1900.97 d, white noise 4214 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.58649 d | 29620 | 0.459 | 25.63 | 1 |  (1 transit with data) |
| 51.87515 d | 16240 | 0.407 | 19.97 | 3 | alias (odd/even depths differ by 10.3σ (20986 and 3275 ppm): an eclipsing binary at 103.7503 d?) |
| 92.91504 d | 17250 | 0.494 | 19.82 | 2 | alias |
| 36.88819 d | 15060 | 0.363 | 18.96 | 4 | alias (odd/even depths differ by 3.6σ (6771 and 16293 ppm): an eclipsing binary at 73.7764 d?) |
| 40.32826 d | 13420 | 0.374 | 17.23 | 3 | alias (odd/even depths differ by 13.5σ (832 and 22227 ppm): an eclipsing binary at 80.6565 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-889 b subtracted; 115,140 points over 1470.42 d, white noise 107.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.77978 d | 36.07 | 4.71 | 6.153 | 48 | alias |
| 64.28324 d | 69.25 | 2.9 | 5.909 | 20 | candidate |
| 2.663319 d | 21.62 | 1.19 | 5.766 | 195 | alias |
| 0.8877749 d | 10.75 | 1.15 | 4.893 | 500 | alias |
| 1.935489 d | 15.75 | 1.16 | 4.881 | 251 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-889 b subtracted; 251,738 points over 5630.8 d, white noise 112.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.92101 d | 54.42 | 4.68 | 5.266 | 20 | alias |
| 48.17128 d | 49.67 | 2.43 | 4.528 | 34 | alias |
| 94.58742 d | 64.38 | 2.71 | 4.37 | 17 | alias |
| 47.67443 d | 47.68 | 2.23 | 4.17 | 33 | alias |
| 48.71361 d | 33.45 | 3.97 | 4.127 | 37 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

