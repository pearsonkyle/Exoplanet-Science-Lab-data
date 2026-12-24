# Kepler-203

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169084431 | 8 | 30 min, 10 min, 2 min | 83,925 | 2458683 to 2460559 |
| Kepler | kplr006062088 | 20 | 29 min, 59 s | 274,625 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 10.95 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 4.626 mmag (an upper bound).

## Kepler-203 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 64 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 400 | folded (SNR 72.7) | — | 0.02226 +0.00029 −0.00030 | 85.11 +0.35 −0.33 | 0.738 +0.023 −0.028 | 8.65 +0.30 −0.31 | 1.987 +0.030 −0.032 | 496 +13 −13 | ok, 394 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 433 transits folded at one period: T0 2455695.27152 ± 0.00161, P 3.1626953 ± 0.0000121 d, 456 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.269 +0.143 −0.127 g/cm³, every a/R★ from it): Rp/R★ 0.02234 +0.00049 −0.00048, i 85.20 +0.33 −0.34°, b 0.733 +0.026 −0.030, a/R★ 8.75 +0.32 −0.30.

**Transits and velocities in one fit** (11 velocities: Gaia RVS, 11): the sets are too coarse for this planet: K < 22590 m/s, mass < 186.7 M Jup (95%), e held.

![Kepler-203 b folded, Kepler](figures/Kepler-203_b_kepler_fold.svg)

## Kepler-203 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 232 | folded (SNR 56.8) | — | 0.02264 +0.00031 −0.00030 | 86.35 +0.21 −0.21 | 0.789 +0.018 −0.021 | 12.38 +0.47 −0.44 | 2.159 +0.034 −0.028 | 512 +14 −14 | ok, 230 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 256 transits folded at one period: T0 2455692.67949 ± 0.00184, P 5.3706271 ± 0.0000234 d, 437 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.269 +0.143 −0.127 g/cm³, every a/R★ from it): Rp/R★ 0.02268 +0.00055 −0.00051, i 86.36 +0.21 −0.22°, b 0.792 +0.020 −0.023, a/R★ 12.46 +0.45 −0.43.

**Transits and velocities in one fit** (11 velocities: Gaia RVS, 11): the sets are too coarse for this planet: K < 21570 m/s, mass < 214.7 M Jup (95%), e held.

![Kepler-203 c folded, Kepler](figures/Kepler-203_c_kepler_fold.svg)

## Kepler-203 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 1.82) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 15.4) | — | 0.01170 +0.00046 −0.00041 | 88.81 +0.42 −0.29 | 0.425 +0.087 −0.137 | 20.40 +0.84 −0.72 | 3.892 +0.137 −0.119 | 137 +11 −10 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455692.07072 ± 0.00329, P 11.3297732 ± 0.0000885 d, 130 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.269 +0.143 −0.127 g/cm³, every a/R★ from it): Rp/R★ 0.01083 +0.00080 −0.00080, i 88.84 +0.59 −0.38°, b 0.418 +0.122 −0.209, a/R★ 20.50 +0.74 −0.71.

**Transits and velocities in one fit** (11 velocities: Gaia RVS, 11): the sets are too coarse for this planet: K < 18760 m/s, mass < 246 M Jup (95%), e held.

![Kepler-203 d folded, Kepler](figures/Kepler-203_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-203 b, Kepler-203 c, Kepler-203 d subtracted; 83,537 points over 1875.84 d, white noise 8991 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.74985 d | 166100 | 2.01 | 28.79 | 1 |  (1 transit with data) |
| 99.23022 d | 33640 | 4.84 | 19.73 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 21.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.6σ; odd/even depths differ by 25.6σ (7262 and 104904 ppm): an eclipsing binary at 198.4604 d?) |
| 95.47613 d | 26300 | 8.73 | 19.37 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 16.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 20.5σ (7222 and 66217 ppm): an eclipsing binary at 190.9523 d?) |
| 98.15234 d | 65840 | 1.22 | 18.26 | 2 | candidate (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.9σ; odd/even depths differ by 21.5σ (15240 and 185438 ppm): an eclipsing binary at 196.3047 d?) |
| 77.85683 d | 56340 | 1.41 | 16.75 | 2 | candidate (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 18.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ (14235 and 56397 ppm): an eclipsing binary at 155.7137 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-203 b, Kepler-203 c, Kepler-203 d subtracted; 273,832 points over 1459.45 d, white noise 187 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.33594 d | 119 | 7.87 | 8.748 | 16 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 8.5; odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (56 and 171 ppm): an eclipsing binary at 158.6719 d?) |
| 99.17015 d | 126.8 | 7.22 | 7.963 | 13 | threshold (inconsistent depths: χ²/dof 8.2) |
| 83.66799 d | 93.39 | 11.1 | 7.607 | 14 | threshold (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 1, 8.7σ; another planet's transit or a gap's edge?)) |
| 88.35941 d | 126.6 | 6.41 | 7.535 | 14 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 1, 8.5σ; another planet's transit or a gap's edge?)) |
| 37.53912 d | 72.35 | 7.53 | 7.506 | 35 | threshold (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 4, 9.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-203 b, Kepler-203 c, Kepler-203 d subtracted; 357,472 points over 5594.7 d, white noise 189.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.18662 d | 79.49 | 3.84 | 6.031 | 48 | alias |
| 56.14514 d | 107.3 | 3.8 | 5.885 | 25 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 37.4) |
| 55.54675 d | 88.87 | 4.65 | 5.554 | 26 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 2, 6.8σ; another planet's transit or a gap's edge?)) |
| 30.60155 d | 57.74 | 5.72 | 5.485 | 48 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 5, 9.3σ; another planet's transit or a gap's edge?)) |
| 44.09221 d | 73.09 | 4.67 | 5.243 | 34 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

