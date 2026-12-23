# Kepler-974

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120418600 | 8 | 30 min, 2 min | 124,591 | 2458683 to 2460533 |
| Kepler | kplr005080636 | 20 | 29 min, 59 s | 504,298 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 9.742 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 11.05 mmag (an upper bound). ZTF r: 34.95 d in 2 of 8 seasons, rms beyond its errors 5.88 mmag (an upper bound). Rotation period: **34.95 d** (ZTF r).

## KOI-1843.03

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 969 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 1839 | part by part | — | 0.01195 +0.00078 −0.00084 | 79.38 +6.95 −7.35 | 0.337 +0.216 −0.219 | 1.81 +0.08 −0.08 | 0.755 +0.050 −0.057 | 143 +19 −19 | ok, 263 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; each part searched for its local period and phase: T0 2455047.16006 ± null, P 0.1768920 ± 6.72e-7 d, 116 ppm in the fold.

Kepler fit: 263 of 1839 windows fitted (one in 7), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.564 +0.562 −0.472 g/cm³, every a/R★ from it): Rp/R★ 0.01423 +0.00147 −0.00149, i 79.44 +7.39 −7.96°, b 0.325 +0.243 −0.225, a/R★ 1.81 +0.09 −0.08.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 6284 m/s, mass < 11.83 M Jup (95%), e held.

![KOI-1843.03 folded, Kepler](figures/KOI-1843.03_kepler_fold.svg)

## Kepler-974 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| Kepler | 224 | folded (SNR 35.3) | — | 0.02436 +0.00051 −0.00059 | 87.61 +0.36 −0.32 | 0.626 +0.051 −0.068 | 15.02 +0.82 −0.69 | 1.732 +0.034 −0.032 | 594 +25 −29 | ok, 224 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 247 transits folded at one period: T0 2455676.00504 ± 0.00145, P 4.1944972 ± 0.0000147 d, 546 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.564 +0.562 −0.472 g/cm³, every a/R★ from it): Rp/R★ 0.02495 +0.00094 −0.00099, i 87.50 +0.34 −0.32°, b 0.652 +0.055 −0.068, a/R★ 14.91 +0.75 −0.69.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 4043 m/s, mass < 21.36 M Jup (95%), e held.

![Kepler-974 b folded, Kepler](figures/Kepler-974_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-974 b, KOI-1843.03 subtracted; 124,072 points over 1849.77 d, white noise 8676 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.57047 d | 14060 | 0.609 | 7.733 | 1 |  (1 transit with data) |
| 94.32992 d | 14430 | 0.609 | 7.725 | 1 |  (1 transit with data) |
| 68.39177 d | 11260 | 0.79 | 7.68 | 2 | alias |
| 97.70253 d | 12250 | 0.79 | 7.664 | 1 |  (1 transit with data) |
| 48.85158 d | 7196 | 0.791 | 7.413 | 4 | candidate (odd/even depths differ by 3.7σ (4419 and 11711 ppm): an eclipsing binary at 97.7032 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-974 b, KOI-1843.03 subtracted; 503,192 points over 1426.42 d, white noise 333 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.04756 d | 788.9 | 0.804 | 8.816 | 4 | alias (one transit deviates (epoch 12, -2.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ) |
| 41.02376 d | 519.1 | 0.815 | 7.829 | 7 | alias (one transit deviates (epoch 34, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ (173 and 826 ppm): an eclipsing binary at 82.0475 d?) |
| 6.355946 d | 152.5 | 1.46 | 7.71 | 145 | alias |
| 20.51186 d | 352.3 | 0.841 | 7.534 | 15 | candidate (one transit deviates (epoch 68, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ (187 and 510 ppm): an eclipsing binary at 41.0237 d?) |
| 85.80505 d | 626.3 | 1.04 | 7.526 | 6 | candidate (odd/even depths differ by 3.2σ (292 and 827 ppm): an eclipsing binary at 171.6101 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-974 b, KOI-1843.03 subtracted; 503,364 points over 1426.42 d, white noise 331.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.04756 d | 794.7 | 0.804 | 9.031 | 4 | alias (one transit deviates (epoch 12, -2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ) |
| 41.02376 d | 544.5 | 0.815 | 8.313 | 7 | candidate (one transit deviates (epoch 34, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ (214 and 833 ppm): an eclipsing binary at 82.0475 d?) |
| 20.51186 d | 363 | 0.841 | 7.856 | 15 | alias (one transit deviates (epoch 68, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ (182 and 536 ppm): an eclipsing binary at 41.0237 d?) |
| 6.355946 d | 153.6 | 1.46 | 7.813 | 145 | alias |
| 88.8994 d | 623.3 | 0.896 | 7.598 | 5 | alias (odd/even depths differ by 3.9σ; odd/even depths differ by 7.1σ (157 and 1339 ppm): an eclipsing binary at 177.7988 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

