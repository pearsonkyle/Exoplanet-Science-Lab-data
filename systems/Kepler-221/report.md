# Kepler-221

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272601375 | 8 | 30 min, 2 min | 107,570 | 2458683 to 2460559 |
| Kepler | kplr009963524 | 22 | 29 min, 59 s | 564,672 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 9.86 ppt. ZTF g: 9.434 d in 2 of 8 seasons, rms beyond its errors 10.79 mmag (an upper bound). ZTF r: 9.365 d in 1 of 8 seasons (not reliable), rms beyond its errors 7.337 mmag (an upper bound). Rotation period: **9.434 d** (ZTF g).

## Kepler-221 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | not recovered (fold SNR 4.11) | — | — | — | — | — | — | — | not run |
| Kepler | 365 | folded (SNR 35.3) | — | 0.01735 +0.00048 −0.00044 | 88.87 +0.72 −0.74 | 0.204 +0.126 −0.128 | 10.33 +0.25 −0.30 | 2.054 +0.044 −0.046 | 301 +17 −15 | ok, 182 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 395 transits folded at one period: T0 2455689.86775 ± 0.00154, P 2.7959061 ± 0.0000103 d, 323 ppm in the fold.

Kepler fit: 182 of 363 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.725 +0.233 −0.237 g/cm³, every a/R★ from it): Rp/R★ 0.01716 +0.00114 −0.00117, i 88.11 +1.19 −0.93°, b 0.341 +0.168 −0.213, a/R★ 10.40 +0.29 −0.31.

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 8288 m/s, mass < 53.5 M Jup (95%), e held.

![Kepler-221 b folded, Kepler](figures/Kepler-221_b_kepler_fold.svg)

## Kepler-221 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | not recovered (fold SNR 6.47) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | 164 | 4.23 | 0.03377 +0.00035 −0.00040 | 88.51 +0.33 −0.23 | 0.426 +0.054 −0.082 | 16.40 +0.60 −0.46 | 2.498 +0.016 −0.016 | 1141 +24 −27 | ok, 164 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.47; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 63 windows (the model integrates over the longer exposure).

**All missions on one line:** 164 times over 4.0 yr; T0 2455843.565623 ± 0.000223, P 5.69058657 ± 3.1e-6 d; χ²ᵣ 1.375, scatter 14.92 min (median error 4.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): 725.7 ± 531 ms/yr (ΔBIC 2.527).

![O − C of Kepler-221 c](figures/Kepler-221_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.725 +0.233 −0.237 g/cm³, every a/R★ from it): Rp/R★ 0.03322 +0.00058 −0.00056, i 88.64 +0.30 −0.28°, b 0.394 +0.069 −0.076, a/R★ 16.71 +0.46 −0.50.

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 11470 m/s, mass < 97.84 M Jup (95%), e held.

![Kepler-221 c folded, Kepler](figures/Kepler-221_c_kepler_fold.svg)

## Kepler-221 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 4.46) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | 95 | 5.62 | 0.03184 +0.00033 −0.00038 | 88.56 +0.14 −0.11 | 0.607 +0.030 −0.040 | 24.24 +0.85 −0.69 | 2.643 +0.023 −0.021 | 1014 +21 −24 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.46; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 95 times over 3.9 yr; T0 2455883.868155 ± 0.000396, P 10.04158680 ± 1.0e-5 d; χ²ᵣ 1.508, scatter 12.5 min (median error 5.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2966 ± 1810 ms/yr (ΔBIC 0.5194).

![O − C of Kepler-221 d](figures/Kepler-221_d_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.725 +0.233 −0.237 g/cm³, every a/R★ from it): Rp/R★ 0.03183 +0.00063 −0.00060, i 88.60 +0.13 −0.13°, b 0.594 +0.036 −0.039, a/R★ 24.40 +0.68 −0.73.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 10230 m/s, mass < 104.1 M Jup (95%), e held.

![Kepler-221 d folded, Kepler](figures/Kepler-221_d_kepler_fold.svg)

## Kepler-221 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 35.8) | — | 0.03383 +0.00075 −0.00073 | 88.69 +0.06 −0.07 | 0.831 +0.016 −0.016 | 36.31 +1.12 −1.24 | 2.374 +0.052 −0.049 | 1144 +51 −49 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 62 transits folded at one period: T0 2455681.28931 ± 0.00156, P 18.3696997 ± 0.0000684 d, 917 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.725 +0.233 −0.237 g/cm³, every a/R★ from it): Rp/R★ 0.03377 +0.00093 −0.00083, i 88.69 +0.06 −0.06°, b 0.833 +0.015 −0.017, a/R★ 36.50 +1.01 −1.09.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 12150 m/s, mass < 157.9 M Jup (95%), e held.

![Kepler-221 e folded, Kepler](figures/Kepler-221_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-221 b, Kepler-221 c, Kepler-221 d, Kepler-221 e subtracted; 107,069 points over 1875.84 d, white noise 8206 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.54336 d | 14890 | 4.94 | 13.03 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 24, -2.7σ; another planet's transit or a gap's edge?)) |
| 74.77458 d | 14860 | 4.94 | 13.02 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 22, -2.7σ; another planet's transit or a gap's edge?)) |
| 81.55892 d | 18800 | 4.56 | 12.38 | 1 |  (1 transit with data) |
| 74.19057 d | 18030 | 3.2 | 9.585 | 1 |  (1 transit with data) |
| 84.66023 d | 7154 | 4.54 | 9.32 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.8σ; odd/even depths differ by 8.9σ (3113 and 18715 ppm): an eclipsing binary at 169.3205 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-221 b, Kepler-221 c, Kepler-221 d, Kepler-221 e subtracted; 562,685 points over 1450.04 d, white noise 175.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.52277 d | 515.1 | 6.6 | 15.21 | 14 | residue (inconsistent depths: χ²/dof 41.9; odd/even depths differ by 8.2σ; odd/even depths differ by 7.7σ (215 and 748 ppm): an eclipsing binary at 151.0455 d?; secondary eclipse at phase 0.622, 54% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |
| 27.97228 d | 291.9 | 6.77 | 14.34 | 39 | threshold (inconsistent depths: χ²/dof 8.1; odd/even depths differ by 3.1σ (230 and 355 ppm): an eclipsing binary at 55.9446 d?; secondary eclipse at phase 0.486, 63% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 99.704 d | 492.4 | 7.39 | 13.48 | 11 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 38.6; odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (193 and 682 ppm): an eclipsing binary at 199.4080 d?) |
| 55.93721 d | 350.5 | 8.39 | 13.42 | 20 | residue (inconsistent depths: χ²/dof 8.4; secondary eclipse at phase 0.245, 77% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 70.34901 d | 506.2 | 4.85 | 12.91 | 13 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 36.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-221 b, Kepler-221 c, Kepler-221 d, Kepler-221 e subtracted; 669,866 points over 5594.7 d, white noise 822.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.97178 d | 285.7 | 6.78 | 15.2 | 47 | threshold (inconsistent depths: χ²/dof 6.8; odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (211 and 363 ppm): an eclipsing binary at 55.9436 d?; secondary eclipse at phase 0.486, 69% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |
| 55.93897 d | 381 | 7.15 | 14.75 | 24 | alias (inconsistent depths: χ²/dof 7.0; secondary eclipse at phase 0.244, 75% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 28.45651 d | 294.8 | 5.22 | 13.82 | 44 | residue (inconsistent depths: χ²/dof 24.1; odd/even transits offset by 65.7 min (5.1σ): an eccentric eclipsing binary at 56.9130 d?; secondary eclipse at phase 0.783, 87% of the transit's depth (SNR 11.3): a companion that bright is a star (eclipsing binary)) |
| 70.34221 d | 452.8 | 6.05 | 13.64 | 14 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 44.7) |
| 75.54509 d | 396 | 7.85 | 13.37 | 17 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 27.7; odd/even depths differ by 5.9σ; odd/even depths differ by 5.7σ (199 and 541 ppm): an eclipsing binary at 151.0902 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

