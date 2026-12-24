# Kepler-325

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267671250 | 3 | 2 min | 46,491 | 2460480 to 2460559 |
| Kepler | kplr011709244 | 22 | 29 min, 59 s | 412,362 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 18.25 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 16.4 mmag (an upper bound).

## Kepler-325 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 278 | folded (SNR 49.5) | — | 0.02941 +0.00044 −0.00041 | 86.82 +0.21 −0.23 | 0.755 +0.023 −0.025 | 13.62 +0.50 −0.51 | 1.787 +0.031 −0.030 | 865 +26 −24 | ok, 277 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 298 transits folded at one period: T0 2455695.01075 ± 0.00149, P 4.5444341 ± 0.000016 d, 763 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.342 +0.293 −0.248 g/cm³, every a/R★ from it): Rp/R★ 0.03063 +0.00095 −0.00092, i 86.79 +0.23 −0.21°, b 0.766 +0.025 −0.028, a/R★ 13.67 +0.55 −0.50.

**Velocities:** no velocities.

![Kepler-325 b folded, Kepler](figures/Kepler-325_b_kepler_fold.svg)

## Kepler-325 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 21.8) | — | 0.02835 +0.00093 −0.00104 | 88.17 +0.10 −0.10 | 0.861 +0.018 −0.022 | 27.00 +1.11 −0.96 | 2.034 +0.082 −0.091 | 804 +54 −58 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455691.41366 ± 0.00147, P 12.7622946 ± 0.0000446 d, 594 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.342 +0.293 −0.248 g/cm³, every a/R★ from it): Rp/R★ 0.02819 +0.00099 −0.00107, i 88.19 +0.10 −0.10°, b 0.862 +0.020 −0.021, a/R★ 27.22 +1.09 −1.00.

**Velocities:** no velocities.

![Kepler-325 c folded, Kepler](figures/Kepler-325_c_kepler_fold.svg)

## Kepler-325 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.17) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 18.5) | — | 0.02826 +0.00086 −0.00081 | 89.22 +0.06 −0.05 | 0.779 +0.024 −0.028 | 57.02 +2.36 −2.08 | 3.482 +0.094 −0.091 | 799 +49 −45 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455702.61700 ± 0.0027, P 38.7149171 ± 0.000248 d, 642 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.342 +0.293 −0.248 g/cm³, every a/R★ from it): Rp/R★ 0.02838 +0.00088 −0.00081, i 89.22 +0.06 −0.05°, b 0.775 +0.023 −0.028, a/R★ 57.04 +2.29 −2.09.

**Velocities:** no velocities.

![Kepler-325 d folded, Kepler](figures/Kepler-325_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-325 b, Kepler-325 c, Kepler-325 d subtracted; 46,230 points over 79.3182 d, white noise 19720 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.06088 d | 8396 | 3.87 | 7.486 | 4 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 13.9) |
| 23.3832 d | 5356 | 7.15 | 6.464 | 4 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 5.0σ (14072 and 2866 ppm): an eclipsing binary at 46.7664 d?) |
| 18.2343 d | 12080 | 1.46 | 6.301 | 4 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |
| 4.397804 d | 4764 | 2.05 | 5.567 | 14 | unstable |
| 3.93139 d | 4198 | 1.91 | 5.204 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-325 b, Kepler-325 c, Kepler-325 d subtracted; 411,261 points over 1459.45 d, white noise 390.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.56436 d | 110.7 | 8.88 | 9.013 | 92 | residue (inconsistent depths: χ²/dof 4.4) |
| 90.46186 d | 345.1 | 5.55 | 8.637 | 14 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 15.7; odd/even depths differ by 4.0σ; odd/even depths differ by 3.7σ (237 and 532 ppm): an eclipsing binary at 180.9237 d?) |
| 20.95517 d | 113.8 | 8.14 | 7.352 | 63 | candidate (inconsistent depths: χ²/dof 2.8) |
| 6.985633 d | 73.26 | 6.49 | 7.117 | 183 | alias (inconsistent depths: χ²/dof 2.3) |
| 6.835213 d | 63.42 | 7 | 6.478 | 186 | alias (inconsistent depths: χ²/dof 3.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-325 b, Kepler-325 c, Kepler-325 d subtracted; 457,700 points over 5594.69 d, white noise 416.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.4617 d | 351.3 | 5.62 | 9.148 | 15 | alias (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 15.8; odd/even depths differ by 4.3σ; odd/even depths differ by 4.0σ (237 and 549 ppm): an eclipsing binary at 180.9234 d?) |
| 13.56532 d | 116.2 | 7.61 | 8.98 | 98 | unstable (inconsistent depths: χ²/dof 4.2) |
| 70.35545 d | 204.4 | 11.2 | 8.327 | 18 | candidate (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 16.2) |
| 44.4278 d | 228.4 | 5.65 | 7.754 | 27 | candidate (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 9.1) |
| 39.04206 d | 224 | 4.24 | 7.511 | 35 | residue (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 6.7) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

