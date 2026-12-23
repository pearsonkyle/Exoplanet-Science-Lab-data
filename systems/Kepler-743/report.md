# Kepler-743

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271760755 | 10 | 30 min, 2 min | 151,579 | 2458683 to 2460559 |
| Kepler | kplr007295235 | 23 | 29 min, 59 s | 457,321 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 3.369 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-743 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | not recovered (fold SNR 4.01) | — | — | — | — | — | — | — | not run |
| Kepler | 401 | folded (SNR 52.6) | — | 0.01568 +0.00053 −0.00044 | 84.31 +0.20 −0.20 | 0.927 +0.005 −0.006 | 9.35 +0.29 −0.26 | 1.083 +0.020 −0.019 | 246 +17 −13 | ok, 392 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 436 transits folded at one period: T0 2455689.36478 ± 0.00089, P 3.1792627 ± 0.00000666 d, 173 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 2196 m/s, mass < 15.37 M Jup (95%), e held.

![Kepler-743 b folded, Kepler](figures/Kepler-743_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-743 b subtracted; 151,050 points over 1875.84 d, white noise 3172 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.46349 d | 2792 | 3.57 | 8.636 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 66.89123 d | 1726 | 3.88 | 7.491 | 3 | candidate (single event: one transit carries 81% of the SNR²; odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (2781 and 1089 ppm): an eclipsing binary at 133.7825 d?) |
| 95.27701 d | 2749 | 4.23 | 7.26 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 69.42326 d | 1674 | 3.28 | 7.215 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 26, 3.1σ; another planet's transit or a gap's edge?)) |
| 68.17088 d | 1596 | 3.28 | 7.103 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 26, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (570 and 2111 ppm): an eclipsing binary at 136.3418 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-743 b subtracted; 456,156 points over 1470.42 d, white noise 79.54 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.28127 d | 68.02 | 2.91 | 7.405 | 20 | candidate (inconsistent depths: χ²/dof 3.0) |
| 1.531784 d | 8.102 | 3.61 | 6.446 | 836 | alias (inconsistent depths: χ²/dof 1.7) |
| 1.116187 d | 9.286 | 2.08 | 6.445 | 1153 | alias (inconsistent depths: χ²/dof 1.4) |
| 4.430632 d | 13.44 | 3.75 | 6.427 | 291 | alias (inconsistent depths: χ²/dof 1.5) |
| 3.534047 d | 10.35 | 4.35 | 6.059 | 369 | alias (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-743 b subtracted; 607,380 points over 5605.67 d, white noise 82.81 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.23407 d | 83.11 | 2.76 | 7.953 | 16 | alias (inconsistent depths: χ²/dof 8.8; odd/even depths differ by 3.5σ) |
| 62.28135 d | 68.07 | 2.93 | 7.712 | 25 | alias (inconsistent depths: χ²/dof 2.6) |
| 63.60983 d | 38.44 | 7.42 | 7.494 | 23 | alias |
| 86.26985 d | 66.25 | 3.79 | 7.4 | 18 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 7.0) |
| 59.33373 d | 52.74 | 3.63 | 6.904 | 26 | candidate (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 6.0) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

