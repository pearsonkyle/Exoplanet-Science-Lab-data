# Kepler-304

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377909730 | 8 | 2 min | 147,393 | 2459391 to 2460559 |
| Kepler | kplr005371776 | 20 | 29 min, 59 s | 443,517 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 24.83 ppt. ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-304 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 3.39) | — | — | — | — | — | — | — | not run |
| Kepler | 279 | 267 | 4.59 | 0.03976 +0.00047 −0.00041 | 87.18 +0.28 −0.27 | 0.589 +0.037 −0.041 | 11.96 +0.41 −0.39 | 1.808 +0.011 −0.014 | 1581 +37 −33 | ok, not converged, 267 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.39; 7.1 and above the same search at other phases are needed).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 267 times over 4.0 yr; T0 2455764.525970 ± 0.000196, P 3.29570394 ± 1.5e-6 d; χ²ᵣ 1.267, scatter 5.537 min (median error 4.59 min). No flag.

No period stands out in the O − C.

Period change (not significant): -58.41 ± 262 ms/yr (ΔBIC 5.524).

![O − C of Kepler-304 b](figures/Kepler-304_b_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.165 +0.309 −0.296 g/cm³, every a/R★ from it): Rp/R★ 0.03973 +0.00079 −0.00078, i 87.44 +0.33 −0.29°, b 0.546 +0.046 −0.057, a/R★ 12.20 +0.38 −0.39.

**Velocities:** no velocities.

![Kepler-304 b folded, Kepler](figures/Kepler-304_b_kepler_fold.svg)

## Kepler-304 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 170 | folded (SNR 38.4) | — | 0.03496 +0.00125 −0.00117 | 86.86 +0.13 −0.12 | 0.911 +0.008 −0.009 | 16.62 +0.58 −0.50 | 1.202 +0.035 −0.034 | 1222 +89 −80 | ok, 170 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455693.71492 ± 0.00087, P 5.3159612 ± 0.000011 d, 850 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.165 +0.309 −0.296 g/cm³, every a/R★ from it): Rp/R★ 0.03419 +0.00165 −0.00140, i 86.89 +0.12 −0.13°, b 0.910 +0.012 −0.012, a/R★ 16.78 +0.53 −0.54.

**Velocities:** no velocities.

![Kepler-304 c folded, Kepler](figures/Kepler-304_c_kepler_fold.svg)

## Kepler-304 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 5.18) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | 93 | 7.27 | 0.03258 +0.00061 −0.00052 | 89.36 +0.34 −0.28 | 0.280 +0.109 −0.148 | 24.99 +0.75 −0.88 | 2.930 +0.031 −0.030 | 1061 +40 −33 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.18; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 93 times over 3.9 yr; T0 2455682.213402 ± 0.000545, P 9.65347733 ± 1.2e-5 d; χ²ᵣ 1.163, scatter 11.29 min (median error 7.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2453 ± 2120 ms/yr (ΔBIC 2.976).

![O − C of Kepler-304 d](figures/Kepler-304_d_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.165 +0.309 −0.296 g/cm³, every a/R★ from it): Rp/R★ 0.03310 +0.00093 −0.00092, i 89.19 +0.30 −0.23°, b 0.352 +0.089 −0.127, a/R★ 24.98 +0.79 −0.80.

**Velocities:** no velocities.

![Kepler-304 d folded, Kepler](figures/Kepler-304_d_kepler_fold.svg)

## Kepler-304 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 138 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 609 | folded (SNR 22.1) | — | 0.01491 +0.00072 −0.00071 | 85.43 +0.78 −0.65 | 0.570 +0.068 −0.087 | 7.17 +0.27 −0.24 | 1.350 +0.065 −0.071 | 222 +22 −21 | ok, 305 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 649 transits folded at one period: T0 2455694.65587 ± 0.0011, P 1.4991441 ± 0.00000392 d, 229 ppm in the fold.

Kepler fit: 305 of 609 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 3.165 +0.309 −0.296 g/cm³, every a/R★ from it): Rp/R★ 0.01292 +0.00282 −0.00228, i 85.43 +2.66 −2.09°, b 0.576 +0.260 −0.338, a/R★ 7.22 +0.23 −0.23.

**Velocities:** no velocities.

![Kepler-304 e folded, Kepler](figures/Kepler-304_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-304 b, Kepler-304 c, Kepler-304 d, Kepler-304 e subtracted; 146,866 points over 1168.55 d, white noise 26100 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.98. Listed: 57.18251 d (114100 ppm, SNR 24.33, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.11049 d | 184100 | 0.798 | 29.55 | 1 | alias (1 transit with data) |
| 99.41373 d | 184200 | 0.797 | 29.54 | 1 | alias (1 transit with data; odd/even depths differ by 15.2σ (184728 and 17522 ppm): an eclipsing binary at 198.8275 d?) |
| 84.11931 d | 183600 | 0.797 | 29.5 | 1 | alias (1 transit with data; odd/even depths differ by 15.2σ (184703 and 17510 ppm): an eclipsing binary at 168.2386 d?) |
| 57.18251 d | 114100 | 0.798 | 24.33 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -12.7σ; another planet's transit or a gap's edge?)) |
| 85.8175 d | 93150 | 0.821 | 22.46 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, 14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.5σ; odd/even depths differ by 19.4σ (181885 and 20094 ppm): an eclipsing binary at 171.6350 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-304 b, Kepler-304 c, Kepler-304 d, Kepler-304 e subtracted; 442,141 points over 1459.46 d, white noise 322.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.52276 d | 209.6 | 6.99 | 8.9 | 22 | alias (one transit deviates (epoch 9, 4.1σ; another planet's transit or a gap's edge?); odd/even transits offset by -114.9 min (3.3σ): an eccentric eclipsing binary at 85.0455 d?) |
| 47.70094 d | 188.6 | 9.85 | 8.853 | 18 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 14.0; odd/even depths differ by 3.4σ; odd/even depths differ by 3.2σ (133 and 270 ppm): an eclipsing binary at 95.4019 d?) |
| 86.68754 d | 231.9 | 11.1 | 8.593 | 10 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, 12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.6σ (425 and 115 ppm): an eclipsing binary at 173.3751 d?) |
| 28.4908 d | 145.4 | 8.3 | 8.316 | 32 | residue (inconsistent depths: χ²/dof 3.2) |
| 66.13606 d | 187.2 | 10.1 | 8.188 | 16 | residue (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 4, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (110 and 265 ppm): an eclipsing binary at 132.2721 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-304 b, Kepler-304 c, Kepler-304 d, Kepler-304 e subtracted; 589,208 points over 5594.69 d, white noise 1515 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.91157 d | 324.3 | 4.85 | 7.152 | 11 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 3, 6.9σ; another planet's transit or a gap's edge?)) |
| 36.30196 d | 213.8 | 2.48 | 5.768 | 32 | alias |
| 48.49273 d | 303.6 | 1.61 | 5.686 | 22 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 7, 5.8σ; another planet's transit or a gap's edge?)) |
| 20.84016 d | 213.6 | 1.38 | 5.67 | 44 | alias |
| 40.48589 d | 138.7 | 6.32 | 5.576 | 28 | alias (one transit deviates (epoch 8, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

