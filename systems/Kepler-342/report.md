# Kepler-342

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63293562 | 10 | 30 min, 10 min, 2 min | 86,821 | 2458683 to 2460559 |
| Kepler | kplr009892816 | 19 | 29 min, 59 s | 289,780 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 13.23 ppt. ZTF g: 8.553 d in 1 of 1 seasons (not reliable), rms beyond its errors 8.141 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-342 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 82 | folded (SNR 35.5) | — | 0.01497 +0.00025 −0.00026 | 87.95 +0.15 −0.16 | 0.724 +0.028 −0.029 | 20.21 +0.80 −0.74 | 4.076 +0.069 −0.072 | 224 +7 −8 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455678.66746 ± 0.00349, P 15.1702010 ± 0.000128 d, 195 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.690 +0.069 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.01544 +0.00043 −0.00043, i 87.97 +0.13 −0.15°, b 0.722 +0.027 −0.030, a/R★ 20.32 +0.66 −0.64.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 3989 m/s, mass < 56.67 M Jup (95%), e held.

![Kepler-342 b folded, Kepler](figures/Kepler-342_b_kepler_fold.svg)

## Kepler-342 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 18.3) | — | 0.01506 +0.00072 −0.00064 | 88.21 +0.08 −0.08 | 0.911 +0.011 −0.012 | 29.12 +1.19 −1.05 | 3.068 +0.127 −0.107 | 227 +22 −19 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 51 transits folded at one period: T0 2455683.33149 ± 0.00241, P 26.2346042 ± 0.000154 d, 157 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.690 +0.069 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.01572 +0.00084 −0.00075, i 88.20 +0.07 −0.07°, b 0.919 +0.009 −0.010, a/R★ 29.28 +0.95 −0.92.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 3438 m/s, mass < 58.19 M Jup (95%), e held.

![Kepler-342 c folded, Kepler](figures/Kepler-342_c_kepler_fold.svg)

## Kepler-342 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.8) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | folded (SNR 22.2) | — | 0.01230 +0.00037 −0.00035 | 89.60 +0.24 −0.21 | 0.270 +0.125 −0.160 | 38.64 +1.33 −1.46 | 7.579 +0.178 −0.182 | 151 +9 −9 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455679.70985 ± 0.00638, P 39.4571870 ± 0.000611 d, 149 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.690 +0.069 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.01202 +0.00039 −0.00042, i 89.64 +0.23 −0.21°, b 0.241 +0.131 −0.150, a/R★ 38.44 +1.25 −1.21.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 2534 m/s, mass < 49.19 M Jup (95%), e held.

![Kepler-342 d folded, Kepler](figures/Kepler-342_d_kepler_fold.svg)

## Kepler-342 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 155 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 742 | folded (SNR 18.8) | — | 0.00633 +0.00028 −0.00026 | 87.65 +1.60 −2.06 | 0.187 +0.157 −0.127 | 4.55 +0.15 −0.14 | 2.725 +0.088 −0.094 | 40 +4 −3 | ok, 369 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 793 transits folded at one period: T0 2455678.34434 ± 0.00242, P 1.6442273 ± 0.00000964 d, 40.4 ppm in the fold.

Kepler fit: 369 of 738 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.690 +0.069 −0.063 g/cm³, every a/R★ from it): Rp/R★ 0.00627 +0.00101 −0.00092, i 84.99 +3.42 −4.15°, b 0.405 +0.336 −0.277, a/R★ 4.62 +0.15 −0.15.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 4176 m/s, mass < 28.59 M Jup (95%), e held.

![Kepler-342 e folded, Kepler](figures/Kepler-342_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-342 b, Kepler-342 c, Kepler-342 d, Kepler-342 e subtracted; 86,358 points over 1875.84 d, white noise 5343 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.47174 d | 14610 | 8.65 | 13.98 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 91.54247 d | 10340 | 3.14 | 9.409 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 84.57272 d | 7375 | 4.78 | 8.833 | 3 | alias (inconsistent depths: χ²/dof 19.3; odd/even depths differ by 4.5σ; odd/even depths differ by 4.6σ (5800 and 16872 ppm): an eclipsing binary at 169.1454 d?) |
| 89.22932 d | 5686 | 6.18 | 8.743 | 4 | alias (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 25.6) |
| 95.84395 d | 10500 | 2.23 | 8.514 | 2 | alias (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-342 b, Kepler-342 c, Kepler-342 d, Kepler-342 e subtracted; 288,917 points over 1426.42 d, white noise 114.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.84355 d | 70.07 | 8.63 | 7.735 | 14 | threshold |
| 34.52271 d | 31.9 | 10.5 | 6.29 | 37 | candidate (one transit deviates (epoch 21, 2.7σ; another planet's transit or a gap's edge?)) |
| 13.68124 d | 47.71 | 1.77 | 6.281 | 88 | alias |
| 39.49063 d | 35.73 | 9.27 | 6.026 | 30 | residue |
| 0.6370979 d | 19.93 | 0.387 | 5.702 | 254 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-342 b, Kepler-342 c, Kepler-342 d, Kepler-342 e subtracted; 375,378 points over 5594.69 d, white noise 117.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.84531 d | 70.33 | 8.63 | 7.709 | 16 | alias |
| 47.32943 d | 97.71 | 1.16 | 5.58 | 15 | alias (one transit deviates (epoch 29, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |
| 71.93065 d | 49.78 | 8.2 | 5.566 | 20 | alias |
| 40.74483 d | 36.2 | 6.25 | 5.065 | 38 | alias |
| 45.21843 d | 50.5 | 2.88 | 4.515 | 33 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

