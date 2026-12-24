# Kepler-1987

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271958892 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr007376983 | 17 | 29 min, 59 s | 325,192 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 39.43 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 3.493 mmag (an upper bound).

## Kepler-1987 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 3.38) | — | — | — | — | — | — | — | not run |
| Kepler | 384 | folded (SNR 15.2) | — | 0.01551 +0.00075 −0.00065 | 88.22 +1.16 −1.33 | 0.305 +0.196 −0.197 | 9.74 +0.54 −0.66 | 1.771 +0.080 −0.093 | 241 +24 −20 | ok, 384 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 410 transits folded at one period: T0 2455804.07223 ± 0.00141, P 2.3458793 ± 0.00000927 d, 246 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.748 +0.613 −0.463 g/cm³, every a/R★ from it): Rp/R★ 0.01615 +0.00190 −0.00168, i 87.60 +1.53 −1.56°, b 0.386 +0.246 −0.244, a/R★ 9.28 +0.64 −0.55.

**Velocities:** no velocities.

![Kepler-1987 b folded, Kepler](figures/Kepler-1987_b_kepler_fold.svg)

## Kepler-1987 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 242 | folded (SNR 15.4) | — | 0.01673 +0.00067 −0.00069 | 88.68 +0.89 −0.87 | 0.299 +0.173 −0.200 | 12.87 +0.70 −0.78 | 2.088 +0.082 −0.095 | 280 +23 −22 | ok, 242 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 267 transits folded at one period: T0 2455804.94908 ± 0.00164, P 3.6482558 ± 0.0000167 d, 292 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.748 +0.613 −0.463 g/cm³, every a/R★ from it): Rp/R★ 0.01925 +0.00129 −0.00133, i 89.12 +0.60 −0.86°, b 0.191 +0.185 −0.130, a/R★ 12.46 +0.87 −0.74.

**Velocities:** no velocities.

![Kepler-1987 c folded, Kepler](figures/Kepler-1987_c_kepler_fold.svg)

## Kepler-1987 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.43) | — | — | — | — | — | — | — | not run |
| Kepler | 156 | folded (SNR 52) | — | 0.03374 +0.00104 −0.00100 | 88.65 +0.72 −0.60 | 0.422 +0.138 −0.210 | 17.91 +1.29 −1.52 | 2.274 +0.051 −0.038 | 1139 +71 −66 | ok, 156 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 172 transits folded at one period: T0 2455805.03250 ± 0.00196, P 5.6449304 ± 0.000031 d, 1150 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 34 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.748 +0.613 −0.463 g/cm³, every a/R★ from it): Rp/R★ 0.03488 +0.00114 −0.00124, i 88.18 +0.56 −0.41°, b 0.530 +0.084 −0.139, a/R★ 16.67 +1.16 −0.99.

**Velocities:** no velocities.

![Kepler-1987 d folded, Kepler](figures/Kepler-1987_d_kepler_fold.svg)

## Kepler-1987 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.25) | — | — | — | — | — | — | — | not run |
| Kepler | 99 | folded (SNR 23.8) | — | 0.02491 +0.00115 −0.00090 | 89.15 +0.57 −0.56 | 0.353 +0.189 −0.227 | 23.71 +1.53 −1.89 | 2.675 +0.124 −0.112 | 621 +59 −44 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455803.59690 ± 0.002, P 8.7429668 ± 0.0000489 d, 642 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.748 +0.613 −0.463 g/cm³, every a/R★ from it): Rp/R★ 0.02634 +0.00160 −0.00168, i 88.47 +0.50 −0.31°, b 0.598 +0.088 −0.171, a/R★ 22.31 +1.55 −1.33.

**Velocities:** no velocities.

![Kepler-1987 e folded, Kepler](figures/Kepler-1987_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1987 b, Kepler-1987 c, Kepler-1987 d, Kepler-1987 e subtracted; 36,407 points over 52.6539 d, white noise 39540 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.957206 d | 13770 | 0.952 | 8.174 | 27 | threshold |
| 0.9787593 d | 8298 | 0.93 | 6.806 | 53 | alias (odd/even depths differ by 4.6σ; odd/even depths differ by 4.3σ (13727 and 3271 ppm): an eclipsing binary at 1.9575 d?) |
| 3.916119 d | 16570 | 0.837 | 6.399 | 13 | alias |
| 5.867972 d | 12790 | 1.77 | 5.59 | 9 | alias |
| 2.937147 d | 9607 | 1.52 | 5.446 | 17 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1987 b, Kepler-1987 c, Kepler-1987 d, Kepler-1987 e subtracted; 323,982 points over 1238.55 d, white noise 516.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.53904 d | 239 | 3.24 | 6.313 | 34 | alias |
| 10.22067 d | 169.9 | 2.2 | 5.869 | 89 | alias |
| 1.560011 d | 234.1 | 0.166 | 5.722 | 124 | alias |
| 1.433168 d | 152.5 | 0.363 | 5.693 | 140 | candidate |
| 1.257602 d | 165 | 0.264 | 5.635 | 159 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1987 b, Kepler-1987 c, Kepler-1987 d, Kepler-1987 e subtracted; 360,514 points over 5373.79 d, white noise 517.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.6057 d | 406.5 | 2.07 | 5.553 | 16 | alias |
| 48.49826 d | 255.1 | 3.4 | 5.226 | 20 | alias |
| 54.55966 d | 373.7 | 1.77 | 4.811 | 16 | alias |
| 29.33304 d | 302 | 1.17 | 4.504 | 16 | candidate |
| 21.56709 d | 152 | 2.59 | 4.06 | 46 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

