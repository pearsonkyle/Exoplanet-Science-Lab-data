# Kepler-619

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417659212 | 3 | 2 min | 46,640 | 2460480 to 2460559 |
| Kepler | kplr010973664 | 19 | 29 min, 59 s | 201,192 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 18.86 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 7.784 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 5.438 mmag (an upper bound).

## Kepler-619 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 34.4) | — | 0.02654 +0.00060 −0.00062 | 87.90 +0.42 −0.38 | 0.536 +0.068 −0.089 | 14.66 +0.70 −0.70 | 2.468 +0.062 −0.051 | 704 +32 −32 | ok, 220 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 250 transits folded at one period: T0 2455696.93214 ± 0.00184, P 5.4042705 ± 0.0000236 d, 730 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.960 +0.253 −0.221 g/cm³, every a/R★ from it): Rp/R★ 0.02621 +0.00090 −0.00093, i 87.82 +0.36 −0.33°, b 0.552 +0.062 −0.078, a/R★ 14.47 +0.60 −0.57. Kepler-619 d: a grazing transit; its Rp/R★ is a lower limit.

**Velocities:** no velocities.

![Kepler-619 b folded, Kepler](figures/Kepler-619_b_kepler_fold.svg)

## Kepler-619 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 1033 | folded (SNR 22.8) | — | 0.01391 +0.00049 −0.00048 | 84.94 +1.58 −1.24 | 0.480 +0.096 −0.139 | 5.40 +0.25 −0.24 | 1.534 +0.069 −0.065 | 194 +14 −13 | ok, 1030 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1103 transits folded at one period: T0 2455694.17428 ± 0.00124, P 1.2084650 ± 0.00000356 d, 194 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.960 +0.253 −0.221 g/cm³, every a/R★ from it): Rp/R★ 0.01263 +0.00109 −0.00107, i 86.27 +2.53 −2.40°, b 0.349 +0.219 −0.236, a/R★ 5.33 +0.22 −0.21. Kepler-619 d: a grazing transit; its Rp/R★ is a lower limit.

**Velocities:** no velocities.

![Kepler-619 c folded, Kepler](figures/Kepler-619_c_kepler_fold.svg)

## Kepler-619 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 27.6) | — | 0.05200 +0.01898 −0.00790 | 87.64 +0.13 −0.13 | 0.979 +0.024 −0.015 | 23.90 +1.07 −0.91 | 1.444 +0.061 −0.063 | 2704 +2335 −759 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 115 transits folded at one period: T0 2455688.60677 ± 0.000856, P 11.6789417 ± 0.0000237 d, 1070 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.960 +0.253 −0.221 g/cm³, every a/R★ from it): Rp/R★ 0.05105 +0.01489 −0.00764, i 87.69 +0.11 −0.14°, b 0.976 +0.021 −0.013, a/R★ 24.18 +1.00 −0.94. Kepler-619 d: a grazing transit; its Rp/R★ is a lower limit.

**Velocities:** no velocities.

![Kepler-619 d folded, Kepler](figures/Kepler-619_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-619 b, Kepler-619 c, Kepler-619 d subtracted; 46,378 points over 79.3183 d, white noise 16510 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.56674 d | 6669 | 7.69 | 9.553 | 5 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 5.7σ (11283 and 3210 ppm): an eclipsing binary at 27.1335 d?) |
| 23.07141 d | 5826 | 8.09 | 9.051 | 4 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 1, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.4σ (11503 and 1868 ppm): an eclipsing binary at 46.1428 d?) |
| 19.7087 d | 7102 | 6.5 | 8.679 | 4 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.4σ (12265 and 3473 ppm): an eclipsing binary at 39.4174 d?) |
| 11.54093 d | 4464 | 8.01 | 8.354 | 6 | residue (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 2, 7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (1829 and 5896 ppm): an eclipsing binary at 23.0819 d?) |
| 12.40744 d | 4215 | 8.21 | 7.474 | 5 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 2, 7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 3.9σ (1410 and 6153 ppm): an eclipsing binary at 24.8149 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-619 b, Kepler-619 c, Kepler-619 d subtracted; 200,445 points over 1459.46 d, white noise 259 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9908781 d | 62.44 | 9.78 | 10.69 | 1278 | threshold (inconsistent depths: χ²/dof 1.8) |
| 1.547925 d | 50.99 | 17.2 | 9.265 | 829 | threshold (inconsistent depths: χ²/dof 2.0) |
| 1.088986 d | 55.59 | 8.19 | 8.315 | 1158 | threshold (inconsistent depths: χ²/dof 1.6) |
| 1.981731 d | 66.64 | 9.52 | 7.962 | 640 | alias (inconsistent depths: χ²/dof 1.8) |
| 1.360989 d | 54.91 | 9.18 | 7.753 | 925 | threshold (inconsistent depths: χ²/dof 1.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-619 b, Kepler-619 c, Kepler-619 d subtracted; 246,913 points over 5594.69 d, white noise 261.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9907491 d | 77.74 | 3.36 | 9.744 | 1327 | variability (inconsistent depths: χ²/dof 1.3) |
| 1.089048 d | 67.61 | 3.46 | 8.152 | 1209 | variability (inconsistent depths: χ²/dof 1.3) |
| 1.360913 d | 71.19 | 3.72 | 7.806 | 963 | variability (inconsistent depths: χ²/dof 1.3) |
| 1.981488 d | 79.87 | 4.2 | 7.525 | 666 | variability (inconsistent depths: χ²/dof 1.4) |
| 2.972429 d | 90.18 | 4.8 | 7.233 | 446 | threshold (inconsistent depths: χ²/dof 1.6) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

