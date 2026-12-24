# Kepler-207

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159217436 | 10 | 30 min, 10 min, 2 min | 103,912 | 2458683 to 2460559 |
| Kepler | kplr006685609 | 21 | 29 min, 59 s | 361,190 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 5.775 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 2.05 mmag (an upper bound).

## Kepler-207 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 159 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 763 | folded (SNR 30.6) | — | 0.00918 +0.00042 −0.00034 | 84.69 +3.18 −2.55 | 0.346 +0.151 −0.204 | 3.74 +0.15 −0.14 | 3.160 +0.121 −0.197 | 84 +8 −6 | ok, 253 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 818 transits folded at one period: T0 2455688.69968 ± 0.00241, P 1.6118979 ± 0.00000916 d, 86.6 ppm in the fold.

Kepler fit: 253 of 758 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.379 +0.050 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.01005 +0.00084 −0.00080, i 83.93 +3.87 −3.79°, b 0.396 +0.239 −0.252, a/R★ 3.73 +0.16 −0.14.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 2758 m/s, mass < 19.24 M Jup (95%), e held.

![Kepler-207 b folded, Kepler](figures/Kepler-207_b_kepler_fold.svg)

## Kepler-207 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 78 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 404 | folded (SNR 21.8) | — | 0.00836 +0.00033 −0.00031 | 87.80 +1.53 −1.53 | 0.218 +0.145 −0.150 | 5.69 +0.18 −0.18 | 4.059 +0.126 −0.143 | 70 +6 −5 | ok, 201 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 430 transits folded at one period: T0 2455688.11469 ± 0.00345, P 3.0715565 ± 0.0000249 d, 73.7 ppm in the fold.

Kepler fit: 201 of 401 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.379 +0.050 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.00885 +0.00089 −0.00084, i 86.05 +2.57 −2.65°, b 0.398 +0.261 −0.260, a/R★ 5.74 +0.24 −0.22.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 3479 m/s, mass < 30.14 M Jup (95%), e held.

![Kepler-207 c folded, Kepler](figures/Kepler-207_c_kepler_fold.svg)

## Kepler-207 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 3.62) | — | — | — | — | — | — | — | not run |
| Kepler | 207 | folded (SNR 73.3) | — | 0.01995 +0.00023 −0.00023 | 85.82 +0.40 −0.41 | 0.645 +0.036 −0.038 | 8.85 +0.36 −0.34 | 4.010 +0.039 −0.033 | 398 +9 −9 | ok, 207 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 227 transits folded at one period: T0 2455689.88818 ± 0.00327, P 5.8680595 ± 0.0000453 d, 389 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.379 +0.050 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.02019 +0.00050 −0.00054, i 85.68 +0.42 −0.41°, b 0.667 +0.039 −0.043, a/R★ 8.84 +0.37 −0.34.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 4019 m/s, mass < 44.21 M Jup (95%), e held.

![Kepler-207 d folded, Kepler](figures/Kepler-207_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-207 b, Kepler-207 c, Kepler-207 d subtracted; 103,378 points over 1875.84 d, white noise 3532 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.8. Listed: 94.30744 d (100800 ppm, SNR 81.83, 2 transits); 97.85379 d (96310 ppm, SNR 75, 3 transits); 14.1974 d (8251 ppm, SNR 24.63, 15 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.34241 d | 195000 | 0.451 | 85.29 | 1 | threshold (1 transit with data) |
| 94.30744 d | 100800 | 0.451 | 81.83 | 2 | threshold (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 7, 53.3σ; another planet's transit or a gap's edge?)) |
| 97.85379 d | 96310 | 0.665 | 75 | 3 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 457.8; odd/even depths differ by 27.3σ) |
| 95.72593 d | 117100 | 0.451 | 67.63 | 0 | threshold (0 transits with data) |
| 99.27046 d | 116800 | 0.451 | 67.2 | 0 | threshold (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-207 b, Kepler-207 c, Kepler-207 d subtracted; 360,350 points over 1470.42 d, white noise 121.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.20387 d | 51.76 | 15.6 | 7.699 | 34 | alias (inconsistent depths: χ²/dof 6.5) |
| 64.49097 d | 79.16 | 8.31 | 6.076 | 17 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 14, 8.8σ; another planet's transit or a gap's edge?)) |
| 3.071776 d | 24.72 | 2.42 | 5.946 | 401 | residue (inconsistent depths: χ²/dof 1.7) |
| 86.02481 d | 85.85 | 6.86 | 5.593 | 14 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 10, 8.6σ; another planet's transit or a gap's edge?)) |
| 54.98623 d | 50.37 | 11.8 | 5.471 | 22 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 5.8) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-207 b, Kepler-207 c, Kepler-207 d subtracted; 463,851 points over 5605.67 d, white noise 124.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.20602 d | 55.17 | 13.5 | 8.031 | 40 | residue (inconsistent depths: χ²/dof 5.8) |
| 62.53515 d | 53.49 | 7.99 | 4.572 | 23 | alias |
| 21.80117 d | 35.92 | 5.33 | 4.516 | 68 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 3.1) |
| 34.54127 d | 36.27 | 8.69 | 4.469 | 45 | alias (one transit deviates (epoch 31, 6.1σ; another planet's transit or a gap's edge?)) |
| 33.8425 d | 37.83 | 7.28 | 4.374 | 44 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 6.6; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (16 and 72 ppm): an eclipsing binary at 67.6850 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

