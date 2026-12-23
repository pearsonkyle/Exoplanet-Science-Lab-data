# KOI-1599

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170647523 | 4 | 2 min | 74,112 | 2460313 to 2460559 |
| Kepler | kplr005474613 | 22 | 29 min, 59 s | 471,034 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 39.8 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 4.125 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 5.145 mmag (an upper bound).

## KOI-1599.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.56) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | folded (SNR 14.4) | — | 0.01469 +0.00059 −0.00048 | 89.71 +0.21 −0.29 | 0.155 +0.157 −0.110 | 30.77 +1.63 −1.50 | 5.032 +0.252 −0.299 | 216 +18 −14 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 65 transits folded at one period: T0 2455687.45242 ± 0.00376, P 20.4060915 ± 0.000182 d, 230 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.406 +0.295 −0.218 g/cm³, every a/R★ from it): Rp/R★ 0.01462 +0.00092 −0.00098, i 89.67 +0.23 −0.35°, b 0.183 +0.190 −0.128, a/R★ 31.39 +2.06 −1.71.

**Velocities:** no velocities.

![KOI-1599.01 folded, Kepler](figures/KOI-1599.01_kepler_fold.svg)

## KOI-1599.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 17.4) | — | 0.01725 +0.00069 −0.00073 | 88.45 +0.24 −0.24 | 0.680 +0.061 −0.074 | 25.04 +1.56 −1.56 | 3.146 +0.140 −0.144 | 297 +24 −25 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 95 transits folded at one period: T0 2455695.60810 ± 0.00272, P 13.6170205 ± 0.0000878 d, 274 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.406 +0.295 −0.218 g/cm³, every a/R★ from it): Rp/R★ 0.01671 +0.00109 −0.00124, i 88.59 +0.51 −0.29°, b 0.593 +0.099 −0.200, a/R★ 23.97 +1.58 −1.31.

**Velocities:** no velocities.

![KOI-1599.02 folded, Kepler](figures/KOI-1599.02_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-1599.01, KOI-1599.02 subtracted; 73,782 points over 246.345 d, white noise 39270 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.448919 d | 8459 | 2.79 | 5.436 | 12 | candidate (single event: one transit carries 50% of the SNR²) |
| 21.03999 d | 8533 | 5.71 | 5.409 | 5 | unstable |
| 0.5111112 d | 2439 | 2.07 | 5.339 | 200 | alias |
| 1.769961 d | 9113 | 0.451 | 5.265 | 58 | candidate |
| 6.654059 d | 7350 | 2.51 | 5.153 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-1599.01, KOI-1599.02 subtracted; 469,719 points over 1459.46 d, white noise 341.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.41542 d | 121.9 | 3.48 | 6.84 | 60 | residue (inconsistent depths: χ²/dof 1.9) |
| 45.60207 d | 209.4 | 2.46 | 6.582 | 27 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 25, 9.2σ; another planet's transit or a gap's edge?)) |
| 44.2364 d | 151.6 | 4.13 | 6.375 | 28 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 25, 8.2σ; another planet's transit or a gap's edge?)) |
| 40.83069 d | 162.5 | 3.02 | 6.045 | 30 | residue |
| 8.195351 d | 141 | 0.751 | 5.679 | 36 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** KOI-1599.01, KOI-1599.02 subtracted; 543,501 points over 5594.7 d, white noise 341.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.41509 d | 126.6 | 3.19 | 6.817 | 65 | residue (one transit deviates (epoch 46, -3.4σ; another planet's transit or a gap's edge?)) |
| 45.6016 d | 214.3 | 2.46 | 6.711 | 29 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 25, 9.2σ; another planet's transit or a gap's edge?)) |
| 44.23604 d | 152.5 | 4.13 | 6.411 | 30 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 25, 8.8σ; another planet's transit or a gap's edge?)) |
| 40.84511 d | 126.3 | 4.75 | 5.994 | 34 | residue |
| 88.46819 d | 299 | 1.82 | 5.993 | 15 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 12, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

