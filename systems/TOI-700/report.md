# TOI-700

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 150428135 | 37 | 2 min | 589,532 | 2458325 to 2460988 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 37 sectors; 5-95 % range 1.515 ppt. ZTF: none (south of its sky, or too bright).

## TOI-700 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 83 | folded (SNR 16.4) | — | 0.02104 +0.00065 −0.00072 | 89.53 +0.29 −0.27 | 0.283 +0.144 −0.176 | 34.63 +1.28 −1.47 | 2.151 +0.052 −0.052 | 443 +28 −30 | ok, 83 windows |

TESS: too shallow to time transit by transit; all 108 transits folded at one period: T0 2459658.31979 ± 0.00176, P 9.9772356 ± 0.0000228 d, 431 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (TESS; one stellar density, 7.492 +0.803 −0.748 g/cm³, every a/R★ from it): Rp/R★ 0.01910 +0.00150 −0.00145, i 89.53 +0.32 −0.35°, b 0.277 +0.204 −0.188, a/R★ 34.03 +1.18 −1.17.

**Transits and velocities in one fit** (236 velocities: HARPS post-2015, 62; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 174; left out as too coarse for this planet: Gaia RVS, ESPRESSO19 SINGLEHR11 · DRS 3.3.10): the amplitude is not measured: K < 0.5881 m/s, mass < 0.002956 M Jup (95%), e 0.256 +0.310 −0.186 (consistent with zero: under 0.8 at 95%). Also fitted as velocity signals: TOI-700 c (K 1.2 m/s), TOI-700 d (K 0.6 m/s), TOI-700 e (K 0.2 m/s).

![TOI-700 b folded, TESS](figures/TOI-700_b_tess_fold.svg)

## TOI-700 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | 46 | 3.06 | 0.05706 +0.00138 −0.00125 | 88.85 +0.05 −0.05 | 0.902 +0.009 −0.011 | 46.68 +1.75 −1.62 | 1.403 +0.029 −0.028 | 3255 +159 −141 | ok, 46 windows |

**All missions on one line:** 46 times over 7.2 yr; T0 2459608.125986 ± 0.000308, P 16.05110532 ± 5.5e-6 d; χ²ᵣ 0.9049, scatter 3.045 min (median error 3.06 min). No flag.

No period stands out in the O − C.

Period change (not significant): 102.9 ± 519 ms/yr (ΔBIC 3.789).

![O − C of TOI-700 c](figures/TOI-700_c_oc.svg)

**All 4 planets of the star in one fit** (TESS; one stellar density, 7.492 +0.803 −0.748 g/cm³, every a/R★ from it): Rp/R★ 0.05686 +0.00187 −0.00165, i 88.89 +0.05 −0.05°, b 0.908 +0.009 −0.011, a/R★ 46.73 +1.61 −1.61.

**Transits and velocities in one fit** (245 velocities: HARPS post-2015, 62; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 177; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 6; left out as too coarse for this planet: Gaia RVS): K 1.14 +0.25 −0.22 m/s, mass 0.0078 +0.0018 −0.0015 M Jup (2.5 M⊕), e 0.062 +0.070 −0.044 (consistent with zero: under 0.185 at 95%). Also fitted as velocity signals: TOI-700 d (K 0.7 m/s), TOI-700 b (K 0.2 m/s), TOI-700 e (K 0.2 m/s).

![TOI-700 c folded, TESS](figures/TOI-700_c_tess_fold.svg)

## TOI-700 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | folded (SNR 14.1) | — | 0.02463 +0.00091 −0.00094 | 89.71 +0.12 −0.08 | 0.424 +0.098 −0.173 | 83.55 +4.41 −3.81 | 3.191 +0.105 −0.098 | 606 +46 −45 | ok, 25 windows |

TESS: too shallow to time transit by transit; all 36 transits folded at one period: T0 2459640.31026 ± 0.00279, P 37.4236081 ± 0.000136 d, 553 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (TESS; one stellar density, 7.492 +0.803 −0.748 g/cm³, every a/R★ from it): Rp/R★ 0.02568 +0.00128 −0.00140, i 89.69 +0.12 −0.09°, b 0.438 +0.116 −0.165, a/R★ 82.16 +2.84 −2.83.

**Transits and velocities in one fit** (237 velocities: HARPS post-2015, 62; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 175; left out as too coarse for this planet: Gaia RVS, ESPRESSO19 SINGLEHR11 · DRS 3.3.10): the amplitude is not measured: K < 1.145 m/s, mass < 0.01017 M Jup (95%), e 0.204 +0.152 −0.131 (consistent with zero: under 0.487 at 95%). Also fitted as velocity signals: TOI-700 c (K 1.1 m/s), TOI-700 b (K 0.3 m/s), TOI-700 e (K 0.2 m/s).

![TOI-700 d folded, TESS](figures/TOI-700_d_tess_fold.svg)

## TOI-700 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | folded (SNR 9.95) | — | 0.01972 +0.00089 −0.00099 | 89.74 +0.17 −0.14 | 0.317 +0.158 −0.203 | 68.16 +2.84 −2.90 | 2.995 +0.139 −0.153 | 389 +36 −38 | ok, 29 windows |

TESS: too shallow to time transit by transit; all 45 transits folded at one period: T0 2459660.05847 ± 0.00312, P 27.8100200 ± 0.000113 d, 366 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (TESS; one stellar density, 7.492 +0.803 −0.748 g/cm³, every a/R★ from it): Rp/R★ 0.02169 +0.00165 −0.00154, i 89.74 +0.17 −0.25°, b 0.304 +0.298 −0.200, a/R★ 67.41 +2.33 −2.32.

**Transits and velocities in one fit** (177 velocities: ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 177; left out as too coarse for this planet: Gaia RVS, HARPS post-2015, ESPRESSO19 SINGLEHR11 · DRS 3.3.10): the amplitude is not measured: K < 0.8955 m/s, mass < 0.006734 M Jup (95%), e 0.326 +0.215 −0.224 (consistent with zero: under 0.657 at 95%). Also fitted as velocity signals: TOI-700 c (K 1.2 m/s), TOI-700 d (K 0.7 m/s), TOI-700 b (K 0.1 m/s).

![TOI-700 e folded, TESS](figures/TOI-700_e_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-700 b, TOI-700 c, TOI-700 d, TOI-700 e subtracted; 587,000 points over 2662.95 d, white noise 1646 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.99156 d | 326.6 | 2.59 | 5.324 | 12 | alias |
| 26.39178 d | 251.6 | 1.98 | 5.137 | 24 | alias |
| 4.963606 d | 327.7 | 0.159 | 4.927 | 163 | alias |
| 80.84425 d | 489.2 | 0.917 | 4.843 | 12 | candidate |
| 16.32765 d | 260.8 | 0.844 | 4.801 | 47 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

