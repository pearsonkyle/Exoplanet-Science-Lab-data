# Kepler-124

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399860218 | 9 | 2 min | 152,557 | 2459391 to 2460559 |
| Kepler | kplr011288051 | 15 | 29 min, 59 s | 208,170 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 9.306 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 7.767 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-124 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 1.68) | — | — | — | — | — | — | — | not run |
| Kepler | 267 | folded (SNR 16.5) | — | 0.01034 +0.00034 −0.00032 | 89.14 +0.59 −0.71 | 0.169 +0.136 −0.116 | 11.26 +0.30 −0.32 | 2.291 +0.066 −0.061 | 107 +7 −7 | ok, 266 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 289 transits folded at one period: T0 2455694.41925 ± 0.00196, P 3.4104651 ± 0.0000159 d, 105 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.336 +0.190 −0.208 g/cm³, every a/R★ from it): Rp/R★ 0.00980 +0.00063 −0.00074, i 89.16 +0.58 −0.88°, b 0.165 +0.171 −0.114, a/R★ 11.28 +0.30 −0.35.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 19960 m/s, mass < 129.7 M Jup (95%), e held.

![Kepler-124 b folded, Kepler](figures/Kepler-124_b_kepler_fold.svg)

## Kepler-124 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | part by part | — | 0.05209 +0.00264 −0.00281 | 89.21 +0.26 −0.19 | 0.407 +0.079 −0.123 | 29.45 +1.01 −1.04 | 3.525 +0.098 −0.079 | 2713 +282 −285 | ok, 17 windows |
| Kepler | 65 | 61 | 8.23 | 0.02463 +0.00039 −0.00043 | 89.59 +0.26 −0.25 | 0.209 +0.114 −0.132 | 29.08 +0.64 −0.91 | 3.633 +0.053 −0.046 | 607 +19 −21 | ok, 61 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459783.43161 ± null, P 14.0085215 ± 0.0295 d, 986 ppm in the fold.

**All missions on one line:** 61 times over 3.9 yr; T0 2455628.220496 ± 0.000827, P 13.82141858 ± 2.6e-5 d; χ²ᵣ 1.371, scatter 9.946 min (median error 8.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): 437.8 ± 4600 ms/yr (ΔBIC 4.098).

![O − C of Kepler-124 c](figures/Kepler-124_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.336 +0.190 −0.208 g/cm³, every a/R★ from it): Rp/R★ 0.02475 +0.00047 −0.00047, i 89.47 +0.28 −0.22°, b 0.268 +0.102 −0.137, a/R★ 28.68 +0.76 −0.88.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 15350 m/s, mass < 164.1 M Jup (95%), e held.

![Kepler-124 c folded, TESS](figures/Kepler-124_c_tess_fold.svg)

![Kepler-124 c folded, Kepler](figures/Kepler-124_c_kepler_fold.svg)

## Kepler-124 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.3) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 16) | — | 0.01527 +0.00053 −0.00062 | 89.40 +0.12 −0.09 | 0.519 +0.067 −0.097 | 49.67 +1.77 −1.56 | 4.144 +0.193 −0.159 | 233 +17 −18 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455698.70418 ± 0.00355, P 30.9503655 ± 0.000261 d, 224 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.336 +0.190 −0.208 g/cm³, every a/R★ from it): Rp/R★ 0.01524 +0.00054 −0.00060, i 89.39 +0.09 −0.09°, b 0.527 +0.061 −0.068, a/R★ 49.09 +1.30 −1.50.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 26260 m/s, mass < 440.3 M Jup (95%), e held.

![Kepler-124 d folded, Kepler](figures/Kepler-124_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-124 b, Kepler-124 c, Kepler-124 d subtracted; 151,798 points over 1168.55 d, white noise 9318 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.30882 d | 5849 | 1.43 | 6.391 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 4.246429 d | 2790 | 0.345 | 6.016 | 50 | candidate |
| 87.45804 d | 6129 | 1.43 | 5.582 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 1.758469 d | 1247 | 0.524 | 5.235 | 124 | candidate |
| 5.311114 d | 2500 | 0.363 | 4.955 | 40 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-124 b, Kepler-124 c, Kepler-124 d subtracted; 207,605 points over 1459.45 d, white noise 201.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.326053 d | 40.48 | 1.94 | 5.907 | 268 | alias |
| 18.67305 d | 135.5 | 0.939 | 5.786 | 5 | candidate |
| 1.383358 d | 53.84 | 0.395 | 5.596 | 83 | candidate |
| 1.308903 d | 54.17 | 0.356 | 5.486 | 89 | alias |
| 1.100684 d | 47.05 | 0.396 | 5.458 | 107 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-124 b, Kepler-124 c, Kepler-124 d subtracted; 338,846 points over 5594.69 d, white noise 213.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.66603 d | 598.4 | 0.371 | 7.478 | 4 | alias (odd/even depths differ by 8.0σ (135 and 1493 ppm): an eclipsing binary at 121.3321 d?) |
| 85.26897 d | 456.5 | 0.849 | 7.341 | 4 | candidate (odd/even depths differ by 3.2σ (247 and 620 ppm): an eclipsing binary at 170.5379 d?) |
| 59.10492 d | 316.5 | 0.816 | 6.85 | 4 | candidate |
| 89.92011 d | 341.9 | 1.45 | 6.845 | 8 | alias |
| 45.96168 d | 265 | 0.816 | 6.647 | 9 | alias (odd/even depths differ by 3.0σ (398 and 158 ppm): an eclipsing binary at 91.9234 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

