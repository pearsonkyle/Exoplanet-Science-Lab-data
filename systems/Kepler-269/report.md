# Kepler-269

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122297877 | 1 | 2 min | 15,232 | 2460480 to 2460506 |
| Kepler | kplr006359320 | 17 | 29 min, 59 s | 290,314 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 55.43 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-269 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 176 | folded (SNR 26.6) | — | 0.02266 +0.00103 −0.00072 | 87.91 +1.47 −2.07 | 0.402 +0.259 −0.273 | 11.02 +0.90 −1.85 | 3.475 +0.080 −0.074 | 514 +48 −32 | ok, 173 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 195 transits folded at one period: T0 2455802.69573 ± 0.00301, P 5.3266983 ± 0.0000449 d, 473 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.875 +0.336 −0.389 g/cm³, every a/R★ from it): Rp/R★ 0.02206 +0.00147 −0.00113, i 87.71 +1.47 −2.08°, b 0.448 +0.243 −0.276, a/R★ 10.95 +1.25 −1.95.

**Velocities:** no velocities.

![Kepler-269 b folded, Kepler](figures/Kepler-269_b_kepler_fold.svg)

## Kepler-269 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 9.2) | — | 0.01455 +0.00100 −0.00079 | 88.33 +1.16 −1.62 | 0.431 +0.258 −0.293 | 14.26 +1.78 −2.46 | 3.918 +0.283 −0.264 | 212 +30 −22 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 129 transits folded at one period: T0 2455801.28543 ± 0.0043, P 8.1280759 ± 0.000111 d, 189 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.875 +0.336 −0.389 g/cm³, every a/R★ from it): Rp/R★ 0.01224 +0.00183 −0.00179, i 88.25 +1.19 −1.33°, b 0.448 +0.267 −0.299, a/R★ 14.51 +1.66 −2.58.

**Velocities:** no velocities.

![Kepler-269 c folded, Kepler](figures/Kepler-269_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-269 b, Kepler-269 c subtracted; 15,118 points over 26.4088 d, white noise 52080 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6619276 d | 14720 | 0.465 | 5.073 | 32 | candidate |
| 0.549713 d | 16890 | 0.285 | 4.988 | 38 | candidate |
| 0.8858444 d | 15820 | 0.513 | 4.977 | 24 | candidate |
| 1.999813 d | 16060 | 1.23 | 4.864 | 10 | candidate |
| 1.323683 d | 19010 | 0.498 | 4.797 | 16 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-269 b, Kepler-269 c subtracted; 289,493 points over 1238.55 d, white noise 567.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Listed: 2.836689 d (123.1 ppm, SNR 9.089, 336 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.836689 d | 123.1 | 2.99 | 9.089 | 336 | threshold |
| 5.673468 d | 144.7 | 2.73 | 7.189 | 167 | unstable |
| 14.18362 d | 192.2 | 3.14 | 6.665 | 70 | alias |
| 11.347 d | 185.6 | 2.58 | 6.247 | 81 | alias |
| 1.418407 d | 63.44 | 2.59 | 6.151 | 672 | alias (odd/even depths differ by 5.8σ; odd/even depths differ by 5.5σ (11 and 125 ppm): an eclipsing binary at 2.8368 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-269 b, Kepler-269 c subtracted; 304,611 points over 5320.88 d, white noise 574.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.4. Listed: 2.836703 d (123.5 ppm, SNR 9.117, 344 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.836703 d | 123.5 | 2.99 | 9.117 | 344 | threshold |
| 5.673399 d | 159.6 | 2.31 | 7.305 | 171 | unstable |
| 1.418401 d | 64.28 | 2.59 | 6.232 | 687 | alias (odd/even depths differ by 5.8σ; odd/even depths differ by 5.6σ (10 and 124 ppm): an eclipsing binary at 2.8368 d?) |
| 8.51017 d | 177.2 | 1.7 | 5.721 | 115 | alias |
| 0.9455639 d | 50.28 | 2.36 | 5.697 | 1030 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

