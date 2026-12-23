# Kepler-515

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 406997913 | 13 | 30 min, 2 min, 3 min | 186,919 | 2458683 to 2460584 |
| Kepler | kplr012785320 | 23 | 29 min, 59 s | 399,489 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 5.93 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 32.02 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 73.22 mmag (an upper bound).

## Kepler-515 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 32.1) | — | 0.01687 +0.00038 −0.00036 | 88.71 +0.08 −0.08 | 0.807 +0.020 −0.023 | 36.03 +1.30 −1.34 | 2.619 +0.079 −0.073 | 285 +13 −12 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455690.07398 ± 0.00231, P 19.9637139 ± 0.000109 d, 224 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-515 b folded, Kepler](figures/Kepler-515_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-515 b subtracted; 185,928 points over 1900.97 d, white noise 5551 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.86296 d | 23680 | 3.07 | 44.69 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -27.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.6σ; odd/even depths differ by 35.5σ (39840 and 1787 ppm): an eclipsing binary at 147.7259 d?) |
| 69.87009 d | 23860 | 3.15 | 44.5 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, -28.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 36.1σ; odd/even depths differ by 35.9σ (-95 and 39362 ppm): an eclipsing binary at 139.7402 d?) |
| 72.32967 d | 17980 | 3.25 | 39.53 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 25, 30.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.3σ; odd/even depths differ by 25.5σ (26014 and 950 ppm): an eclipsing binary at 144.6593 d?) |
| 76.73777 d | 17850 | 3 | 39.07 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, 31.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.7σ; odd/even depths differ by 23.7σ (1978 and 25208 ppm): an eclipsing binary at 153.4755 d?) |
| 96.65625 d | 16790 | 3.35 | 38.97 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, 32.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-515 b subtracted; 398,380 points over 1470.42 d, white noise 114.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Listed: 57.38356 d (180.7 ppm, SNR 17.42, 21 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.38356 d | 180.7 | 3.55 | 17.42 | 21 | threshold |
| 28.69138 d | 82.04 | 3.46 | 11.33 | 43 | alias (inconsistent depths: χ²/dof 5.0; odd/even depths differ by 13.1σ; odd/even depths differ by 12.6σ (181 and -1 ppm): an eclipsing binary at 57.3828 d?) |
| 19.12779 d | 54.35 | 3.57 | 9.345 | 65 | alias (inconsistent depths: χ²/dof 4.4) |
| 14.34612 d | 42.45 | 3.22 | 8.012 | 88 | alias (inconsistent depths: χ²/dof 3.3; odd/even depths differ by 7.3σ; odd/even depths differ by 7.1σ (83 and 7 ppm): an eclipsing binary at 28.6922 d?) |
| 38.25529 d | 65.29 | 3.51 | 7.9 | 32 | alias (inconsistent depths: χ²/dof 4.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-515 b subtracted; 584,484 points over 5630.8 d, white noise 122.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.53253 d | 85.51 | 1.63 | 4.988 | 22 | alias |
| 84.03877 d | 85.74 | 2.02 | 4.963 | 17 | alias (one transit deviates (epoch 6, 3.4σ; another planet's transit or a gap's edge?)) |
| 97.84963 d | 109.2 | 1.07 | 4.608 | 8 | alias |
| 69.88112 d | 54.46 | 2.77 | 4.41 | 22 | alias |
| 58.26851 d | 43.62 | 3.57 | 4.176 | 27 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

