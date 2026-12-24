# Kepler-758

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137968594 | 4 | 2 min | 72,477 | 2460313 to 2460559 |
| Kepler | kplr005880320 | 22 | 29 min, 59 s | 424,114 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 87.02 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 1.936 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 1.22 mmag (an upper bound).

## Kepler-758 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 18.6) | — | 0.01423 +0.00045 −0.00045 | 88.68 +0.73 −0.58 | 0.355 +0.129 −0.188 | 15.32 +0.74 −0.81 | 5.731 +0.142 −0.163 | 202 +13 −13 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 106 transits folded at one period: T0 2455699.79709 ± 0.00478, P 12.1097287 ± 0.000137 d, 201 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.453 +0.071 −0.064 g/cm³, every a/R★ from it): Rp/R★ 0.01357 +0.00116 −0.00120, i 88.35 +0.92 −0.66°, b 0.436 +0.160 −0.239, a/R★ 15.20 +0.75 −0.75.

**Velocities:** no velocities.

![Kepler-758 b folded, Kepler](figures/Kepler-758_b_kepler_fold.svg)

## Kepler-758 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 1.5) | — | — | — | — | — | — | — | not run |
| Kepler | 248 | folded (SNR 14.1) | — | 0.01049 +0.00048 −0.00044 | 88.52 +0.99 −1.30 | 0.202 +0.172 −0.134 | 7.85 +0.36 −0.33 | 4.527 +0.232 −0.210 | 110 +10 −9 | ok, 124 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 264 transits folded at one period: T0 2455693.91253 ± 0.00356, P 4.7579015 ± 0.0000402 d, 103 ppm in the fold.

Kepler fit: 124 of 247 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.453 +0.071 −0.064 g/cm³, every a/R★ from it): Rp/R★ 0.00871 +0.00345 −0.00191, i 83.92 +3.66 −4.87°, b 0.863 +0.680 −0.532, a/R★ 8.15 +0.41 −0.40.

**Velocities:** no velocities.

![Kepler-758 c folded, Kepler](figures/Kepler-758_c_kepler_fold.svg)

## Kepler-758 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 11.5) | — | 0.01304 +0.00062 −0.00063 | 88.71 +0.46 −0.31 | 0.488 +0.088 −0.154 | 21.55 +1.27 −1.09 | 6.452 +0.257 −0.236 | 170 +17 −16 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455697.83101 ± 0.0058, P 20.4962947 ± 0.000282 d, 159 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.453 +0.071 −0.064 g/cm³, every a/R★ from it): Rp/R★ 0.01351 +0.00144 −0.00143, i 88.98 +0.63 −0.69°, b 0.384 +0.250 −0.237, a/R★ 21.58 +1.07 −1.07.

**Velocities:** no velocities.

![Kepler-758 d folded, Kepler](figures/Kepler-758_d_kepler_fold.svg)

## Kepler-758 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 9.81) | — | 0.00968 +0.00050 −0.00048 | 88.56 +0.92 −0.88 | 0.292 +0.163 −0.185 | 11.60 +0.55 −0.49 | 5.172 +0.227 −0.279 | 94 +10 −9 | ok, 145 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 154 transits folded at one period: T0 2455693.01983 ± 0.0046, P 8.1936167 ± 0.0000894 d, 90.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 0.453 +0.071 −0.064 g/cm³, every a/R★ from it): Rp/R★ 0.00888 +0.00225 −0.00196, i 87.02 +1.79 −1.38°, b 0.607 +0.271 −0.361, a/R★ 11.71 +0.58 −0.58.

**Velocities:** no velocities.

![Kepler-758 e folded, Kepler](figures/Kepler-758_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-758 b, Kepler-758 c, Kepler-758 d, Kepler-758 e subtracted; 72,060 points over 246.34 d, white noise 50240 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.516469 d | 20150 | 1.6 | 12.48 | 196 | threshold (secondary eclipse at phase 0.323, 95% of the transit's depth (SNR 12.0): a companion that bright is a star (eclipsing binary)) |
| 0.688626 d | 20050 | 1.62 | 10.85 | 149 | threshold (secondary eclipse at phase 0.505, 93% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |
| 0.860723 d | 20740 | 1.73 | 10.33 | 120 | threshold (secondary eclipse at phase 0.210, 86% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 1.032904 d | 19970 | 1.68 | 9.124 | 101 | threshold (secondary eclipse at phase 0.825, 92% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |
| 1.205059 d | 20910 | 1.55 | 8.375 | 85 | threshold (secondary eclipse at phase 0.152, 89% of the transit's depth (SNR 7.5): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-758 b, Kepler-758 c, Kepler-758 d, Kepler-758 e subtracted; 422,653 points over 1459.46 d, white noise 231.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.570955 d | 68.62 | 2.06 | 5.171 | 131 | alias |
| 2.723786 d | 65.87 | 0.564 | 5.056 | 94 | alias (one transit deviates (epoch 535, 11.0σ; another planet's transit or a gap's edge?)) |
| 2.852358 d | 53.11 | 0.874 | 4.978 | 91 | candidate |
| 18.26073 d | 89.34 | 2.26 | 4.909 | 66 | alias |
| 1.049016 d | 33.01 | 0.764 | 4.758 | 249 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-758 b, Kepler-758 c, Kepler-758 d, Kepler-758 e subtracted; 494,941 points over 5594.69 d, white noise 233.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.926778 d | 41.35 | 1.04 | 4.114 | 154 | candidate |
| 1.548816 d | 30.4 | 1 | 4.072 | 275 | alias (inconsistent depths: χ²/dof 2.1) |
| 3.958148 d | 44.08 | 0.973 | 3.674 | 95 |  (inconsistent depths: χ²/dof 1.9) |
| 3.788475 d | 40.17 | 1.18 | 3.651 | 183 |  (inconsistent depths: χ²/dof 1.6) |
| 0.8607312 d | 21.5 | 0.837 | 3.546 | 422 |  (inconsistent depths: χ²/dof 3.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

