# Kepler-341

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159179987 | 5 | 2 min | 84,354 | 2460313 to 2460559 |
| Kepler | kplr007747425 | 24 | 29 min, 59 s | 539,591 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 20.55 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 6.956 d in 1 of 10 seasons (not reliable), rms beyond its errors 4.961 mmag (an upper bound).

## Kepler-341 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 243 | folded (SNR 12.4) | — | 0.00959 +0.00053 −0.00056 | 88.87 +0.75 −1.03 | 0.210 +0.181 −0.140 | 10.57 +0.43 −0.40 | 3.666 +0.159 −0.170 | 92 +11 −10 | ok, 121 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 261 transits folded at one period: T0 2455693.10561 ± 0.00319, P 5.1956030 ± 0.0000393 d, 85.4 ppm in the fold.

Kepler fit: 121 of 241 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.876 +0.099 −0.092 g/cm³, every a/R★ from it): Rp/R★ 0.01001 +0.00175 −0.00171, i 87.81 +1.45 −1.67°, b 0.412 +0.311 −0.272, a/R★ 10.77 +0.39 −0.39.

**Velocities:** no velocities.

![Kepler-341 b folded, Kepler](figures/Kepler-341_b_kepler_fold.svg)

## Kepler-341 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.55) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 26.5) | — | 0.01515 +0.00036 −0.00038 | 89.14 +0.57 −0.61 | 0.215 +0.141 −0.141 | 14.29 +0.38 −0.48 | 4.222 +0.095 −0.098 | 230 +11 −11 | ok, 155 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455697.26175 ± 0.00366, P 8.0103699 ± 0.0000696 d, 214 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.876 +0.099 −0.092 g/cm³, every a/R★ from it): Rp/R★ 0.01466 +0.00109 −0.00104, i 88.28 +0.72 −0.54°, b 0.433 +0.122 −0.179, a/R★ 14.37 +0.53 −0.52.

**Velocities:** no velocities.

![Kepler-341 c folded, Kepler](figures/Kepler-341_c_kepler_fold.svg)

## Kepler-341 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 42 | folded (SNR 16.2) | — | 0.01461 +0.00054 −0.00052 | 89.37 +0.34 −0.25 | 0.360 +0.122 −0.190 | 32.97 +1.36 −1.48 | 6.079 +0.177 −0.201 | 214 +16 −15 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455696.19200 ± 0.00538, P 27.6666241 ± 0.000353 d, 206 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.876 +0.099 −0.092 g/cm³, every a/R★ from it): Rp/R★ 0.01539 +0.00114 −0.00116, i 89.15 +0.43 −0.25°, b 0.485 +0.137 −0.238, a/R★ 32.84 +1.20 −1.20.

**Velocities:** no velocities.

![Kepler-341 d folded, Kepler](figures/Kepler-341_d_kepler_fold.svg)

## Kepler-341 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.55) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 15.3) | — | 0.01467 +0.00060 −0.00055 | 89.54 +0.25 −0.20 | 0.350 +0.129 −0.182 | 43.75 +1.79 −1.93 | 7.033 +0.227 −0.238 | 215 +18 −16 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455701.32159 ± 0.00607, P 42.4730640 ± 0.000612 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.876 +0.099 −0.092 g/cm³, every a/R★ from it): Rp/R★ 0.01478 +0.00089 −0.00098, i 89.64 +0.23 −0.24°, b 0.277 +0.172 −0.178, a/R★ 43.71 +1.60 −1.59.

**Velocities:** no velocities.

![Kepler-341 e folded, Kepler](figures/Kepler-341_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-341 b, Kepler-341 c, Kepler-341 d, Kepler-341 e subtracted; 83,861 points over 246.344 d, white noise 19520 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.73744 d | 11470 | 3.7 | 6.92 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 8.220576 d | 4448 | 2.74 | 6.536 | 14 | unstable |
| 27.26527 d | 5666 | 6.15 | 6.037 | 3 | residue (single event: one transit carries 72% of the SNR²) |
| 12.14095 d | 5394 | 2.34 | 5.974 | 9 | candidate |
| 18.9497 d | 5836 | 1.67 | 4.745 | 7 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-341 b, Kepler-341 c, Kepler-341 d, Kepler-341 e subtracted; 538,096 points over 1459.45 d, white noise 277.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9062646 d | 32.59 | 0.849 | 5.431 | 377 | alias |
| 3.138234 d | 70.93 | 0.575 | 5.21 | 111 | candidate |
| 1.710558 d | 56.69 | 0.479 | 5.136 | 198 | alias |
| 3.408403 d | 42.4 | 1.66 | 5.12 | 366 | alias |
| 1.058971 d | 42 | 0.521 | 5.059 | 321 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-341 b, Kepler-341 c, Kepler-341 d, Kepler-341 e subtracted; 622,221 points over 5594.69 d, white noise 287.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.55288 d | 108.2 | 4.55 | 4.997 | 22 | alias |
| 28.74036 d | 116.6 | 1.69 | 4.731 | 43 | alias |
| 29.49796 d | 72.41 | 3.71 | 4.447 | 48 | alias |
| 49.9752 d | 104.9 | 2.93 | 4.327 | 29 | candidate |
| 38.16143 d | 76.53 | 4.21 | 4.287 | 36 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

