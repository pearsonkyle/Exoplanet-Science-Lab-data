# Kepler-254

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158665380 | 2 | 2 min | 30,214 | 2460480 to 2460559 |
| Kepler | kplr009334289 | 23 | 29 min, 59 s | 561,634 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 50.53 ppt. ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-254 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 189 | folded (SNR 64) | — | 0.03625 +0.00057 −0.00064 | 88.56 +0.73 −0.53 | 0.371 +0.106 −0.179 | 14.73 +0.78 −0.83 | 2.929 +0.039 −0.034 | 1314 +41 −46 | ok, 189 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 205 transits folded at one period: T0 2455693.55632 ± 0.00256, P 5.8266558 ± 0.0000354 d, 1290 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 63 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.666 +0.132 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.03503 +0.00085 −0.00076, i 89.30 +0.48 −0.60°, b 0.178 +0.139 −0.120, a/R★ 14.41 +0.37 −0.51.

**Velocities:** no velocities.

![Kepler-254 b folded, Kepler](figures/Kepler-254_b_kepler_fold.svg)

## Kepler-254 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 91 | folded (SNR 19) | — | 0.02235 +0.00082 −0.00074 | 89.23 +0.48 −0.41 | 0.328 +0.151 −0.200 | 24.13 +1.09 −1.16 | 3.783 +0.146 −0.174 | 499 +37 −33 | ok, 90 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 96 transits folded at one period: T0 2455695.44452 ± 0.00307, P 12.4121658 ± 0.0000905 d, 481 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.666 +0.132 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.02330 +0.00128 −0.00127, i 88.96 +0.58 −0.34°, b 0.429 +0.139 −0.236, a/R★ 23.85 +0.61 −0.84.

**Velocities:** no velocities.

![Kepler-254 c folded, Kepler](figures/Kepler-254_c_kepler_fold.svg)

## Kepler-254 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 20) | — | 0.02600 +0.00077 −0.00086 | 88.96 +0.20 −0.18 | 0.578 +0.068 −0.085 | 31.94 +1.81 −1.75 | 3.800 +0.106 −0.098 | 676 +41 −44 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455692.49978 ± 0.00317, P 18.7465065 ± 0.000141 d, 629 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 20 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.666 +0.132 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.02888 +0.00130 −0.00147, i 88.75 +0.14 −0.12°, b 0.686 +0.047 −0.066, a/R★ 31.40 +0.80 −1.10.

**Velocities:** no velocities.

![Kepler-254 d folded, Kepler](figures/Kepler-254_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-254 b, Kepler-254 c, Kepler-254 d subtracted; 30,024 points over 79.3179 d, white noise 50560 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.97123 d | 21120 | 2.26 | 5.961 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 9.10097 d | 25860 | 0.9 | 5.666 | 5 | candidate |
| 10.98653 d | 15710 | 2.29 | 5.661 | 5 | alias (single event: one transit carries 54% of the SNR²) |
| 10.69475 d | 27240 | 0.961 | 5.456 | 4 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 7, -2.7σ; another planet's transit or a gap's edge?)) |
| 5.027777 d | 11680 | 2.35 | 5.435 | 8 | candidate (single event: one transit carries 53% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-254 b, Kepler-254 c, Kepler-254 d subtracted; 560,123 points over 1459.46 d, white noise 610.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.84892 d | 387.8 | 2.36 | 6.461 | 24 | alias |
| 17.80176 d | 169.3 | 4.56 | 6.369 | 62 | alias |
| 5.378628 d | 257.8 | 0.649 | 6.209 | 66 | unstable |
| 6.273043 d | 130.2 | 2.54 | 5.959 | 176 | alias |
| 5.826189 d | 105.1 | 3.42 | 5.945 | 190 | residue (one transit deviates (epoch 176, -4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-254 b, Kepler-254 c, Kepler-254 d subtracted; 590,402 points over 5594.69 d, white noise 634.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.151533 d | 252.1 | 0.799 | 6.514 | 65 | alias |
| 42.84871 d | 384.1 | 2.4 | 6.473 | 26 | alias |
| 17.80162 d | 172 | 4.56 | 6.466 | 66 | unstable |
| 17.48333 d | 207.1 | 3.02 | 6.337 | 64 | residue (inconsistent depths: χ²/dof 2.0) |
| 35.47232 d | 375 | 1.91 | 6.096 | 31 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

