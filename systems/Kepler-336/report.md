# Kepler-336

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122298677 | 9 | 30 min, 10 min, 2 min | 88,187 | 2458683 to 2460559 |
| Kepler | kplr006037581 | 19 | 29 min, 59 s | 164,210 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 8.152 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-336 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 114 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 631 | folded (SNR 12.1) | — | 0.00744 +0.00039 −0.00035 | 85.81 +2.79 −3.07 | 0.392 +0.212 −0.251 | 5.32 +0.48 −0.61 | 2.676 +0.151 −0.134 | 55 +6 −5 | ok, 625 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 667 transits folded at one period: T0 2455688.21845 ± 0.00232, P 2.0248203 ± 0.0000111 d, 49.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.686 +0.242 −0.216 g/cm³, every a/R★ from it): Rp/R★ 0.00776 +0.00075 −0.00070, i 86.84 +2.17 −3.16°, b 0.297 +0.256 −0.201, a/R★ 5.30 +0.56 −0.63.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 7930 m/s, mass < 55.29 M Jup (95%), e held.

![Kepler-336 b folded, Kepler](figures/Kepler-336_b_kepler_fold.svg)

## Kepler-336 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 4.93) | — | — | — | — | — | — | — | not run |
| Kepler | 133 | folded (SNR 22.8) | — | 0.01530 +0.00059 −0.00048 | 88.43 +1.02 −1.20 | 0.432 +0.213 −0.267 | 15.66 +1.49 −2.34 | 4.289 +0.102 −0.086 | 234 +18 −15 | ok, 132 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 144 transits folded at one period: T0 2455689.57710 ± 0.0035, P 9.5999086 ± 0.0000791 d, 208 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.686 +0.242 −0.216 g/cm³, every a/R★ from it): Rp/R★ 0.01526 +0.00065 −0.00061, i 88.13 +1.02 −0.93°, b 0.489 +0.153 −0.245, a/R★ 14.95 +1.58 −1.77.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 5652 m/s, mass < 65.83 M Jup (95%), e held.

![Kepler-336 c folded, Kepler](figures/Kepler-336_c_kepler_fold.svg)

## Kepler-336 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | folded (SNR 19.5) | — | 0.01649 +0.00091 −0.00090 | 88.52 +0.69 −0.54 | 0.680 +0.109 −0.240 | 26.34 +5.50 −4.07 | 4.532 +0.164 −0.170 | 272 +31 −29 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 67 transits folded at one period: T0 2455687.77727 ± 0.00335, P 20.6789979 ± 0.000163 d, 270 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.686 +0.242 −0.216 g/cm³, every a/R★ from it): Rp/R★ 0.01680 +0.00073 −0.00066, i 88.34 +0.32 −0.42°, b 0.726 +0.073 −0.081, a/R★ 24.94 +2.64 −2.95.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 6381 m/s, mass < 97.28 M Jup (95%), e held.

![Kepler-336 d folded, Kepler](figures/Kepler-336_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-336 b, Kepler-336 c, Kepler-336 d subtracted; 87,724 points over 1875.84 d, white noise 6287 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.93952 d | 499900 | 0.394 | 118.6 | 1 | threshold (1 transit with data) |
| 72.07038 d | 338300 | 0.394 | 97.5 | 1 | alias (1 transit with data) |
| 90.0883 d | 335400 | 0.394 | 97.02 | 1 | alias (1 transit with data) |
| 60.05887 d | 335400 | 0.394 | 97.02 | 1 | alias (1 transit with data) |
| 86.28998 d | 326900 | 0.394 | 96.23 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-336 b, Kepler-336 c, Kepler-336 d subtracted; 163,604 points over 1470.42 d, white noise 143.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.93443 d | 133.3 | 11.9 | 8.433 | 21 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 9.9; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (235 and 41 ppm): an eclipsing binary at 129.8689 d?) |
| 67.15688 d | 138.8 | 11.7 | 8.426 | 20 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 9.2) |
| 69.92961 d | 142.5 | 11.2 | 8.337 | 20 | residue (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 9.9) |
| 30.37367 d | 86.53 | 10.4 | 7.313 | 42 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 5.1) |
| 17.75798 d | 87.98 | 3.85 | 6.702 | 69 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 3.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-336 b, Kepler-336 c, Kepler-336 d subtracted; 251,371 points over 5605.67 d, white noise 148.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.31732 d | 221.8 | 4.91 | 8.191 | 14 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 2, 11.0σ; another planet's transit or a gap's edge?)) |
| 96.24616 d | 134.2 | 14.1 | 7.673 | 15 | residue (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 9.7σ; another planet's transit or a gap's edge?)) |
| 35.51568 d | 83.66 | 8.59 | 6.068 | 41 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 7, 11.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (147 and 35 ppm): an eclipsing binary at 71.0314 d?) |
| 91.21537 d | 124.7 | 8.56 | 5.878 | 18 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 2, 11.2σ; another planet's transit or a gap's edge?)) |
| 51.29958 d | 106.1 | 5.04 | 5.844 | 32 | candidate (inconsistent depths: χ²/dof 3.6) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

