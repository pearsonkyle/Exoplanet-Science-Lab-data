# Kepler-529

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158108219 | 11 | 30 min, 10 min, 2 min | 84,722 | 2458683 to 2460559 |
| Kepler | kplr010587105 | 15 | 29 min, 59 s | 208,171 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 8.006 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 6.403 mmag (an upper bound).

## Kepler-529 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 135 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 459 | folded (SNR 57.6) | — | 0.01506 +0.00036 −0.00027 | 86.91 +2.10 −2.31 | 0.322 +0.194 −0.213 | 5.99 +0.27 −0.55 | 2.447 +0.027 −0.027 | 227 +11 −8 | ok, 458 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 495 transits folded at one period: T0 2455694.28409 ± 0.00211, P 1.9803558 ± 0.00000993 d, 237 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.000 +0.144 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.01490 +0.00051 −0.00049, i 87.34 +1.75 −1.90°, b 0.279 +0.169 −0.182, a/R★ 5.92 +0.27 −0.36.

**Velocities:** no velocities.

![Kepler-529 b folded, Kepler](figures/Kepler-529_b_kepler_fold.svg)

## Kepler-529 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.74) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 27.1) | — | 0.01606 +0.00057 −0.00057 | 88.07 +0.47 −0.40 | 0.705 +0.067 −0.103 | 20.94 +2.59 −1.99 | 3.424 +0.107 −0.100 | 258 +19 −18 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 81 transits folded at one period: T0 2455690.05779 ± 0.00298, P 12.8344382 ± 0.0000907 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.000 +0.144 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.01652 +0.00055 −0.00052, i 88.04 +0.19 −0.26°, b 0.705 +0.048 −0.045, a/R★ 20.57 +0.94 −1.24.

**Velocities:** no velocities.

![Kepler-529 c folded, Kepler](figures/Kepler-529_c_kepler_fold.svg)

## Kepler-529 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 17.5) | — | 0.01298 +0.00047 −0.00045 | 89.56 +0.29 −0.32 | 0.322 +0.188 −0.207 | 40.78 +2.54 −3.03 | 6.382 +0.268 −0.251 | 168 +12 −11 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455686.22731 ± 0.00536, P 35.8661102 ± 0.000456 d, 179 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.000 +0.144 −0.169 g/cm³, every a/R★ from it): Rp/R★ 0.01281 +0.00064 −0.00057, i 89.57 +0.28 −0.28°, b 0.308 +0.177 −0.196, a/R★ 40.82 +1.87 −2.45.

**Velocities:** no velocities.

![Kepler-529 d folded, Kepler](figures/Kepler-529_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-529 b, Kepler-529 c, Kepler-529 d subtracted; 84,255 points over 1875.84 d, white noise 6637 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.21851 d | 483100 | 0.348 | 92.94 | 1 | residue (1 transit with data) |
| 92.25394 d | 505200 | 0.348 | 85.61 | 0 | residue (0 transits with data) |
| 66.19186 d | 224900 | 0.348 | 63.75 | 1 | residue (1 transit with data) |
| 82.11117 d | 212400 | 0.348 | 60.43 | 1 | residue (1 transit with data) |
| 70.48852 d | 108700 | 0.604 | 55.7 | 3 | residue (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 16, -40.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.8σ; odd/even depths differ by 39.0σ (274174 and 83218 ppm): an eclipsing binary at 140.9770 d?; odd/even transits offset by 19.6 min (76.1σ): an eccentric eclipsing binary at 140.9770 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-529 b, Kepler-529 c, Kepler-529 d subtracted; 207,646 points over 1459.45 d, white noise 162.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.980322 d | 37.86 | 1.1 | 6.587 | 153 | residue |
| 3.011523 d | 37.48 | 1.36 | 5.837 | 232 | candidate |
| 6.461139 d | 52.57 | 1.26 | 5.461 | 84 | alias |
| 3.436909 d | 29 | 2.21 | 5.403 | 267 | alias |
| 1.054991 d | 34.83 | 0.442 | 5.3 | 110 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-529 b, Kepler-529 c, Kepler-529 d subtracted; 291,941 points over 5594.69 d, white noise 165.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.20004 d | 116.7 | 2.15 | 5.2 | 23 | alias |
| 53.47107 d | 41.49 | 8.28 | 4.26 | 25 | residue |
| 26.73308 d | 69.15 | 1.79 | 3.987 | 41 |  |
| 7.277458 d | 46.02 | 1.07 | 3.986 | 59 |  |
| 21.47826 d | 40.96 | 3.75 | 3.945 | 55 |  |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

