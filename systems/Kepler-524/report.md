# Kepler-524

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27914389 | 12 | 30 min, 10 min, 3 min, 2 min | 126,117 | 2458683 to 2460584 |
| Kepler | kplr011361646 | 18 | 29 min, 59 s | 221,464 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 8.575 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 3.275 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-524 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 153 | folded (SNR 39.5) | — | 0.01514 +0.00027 −0.00028 | 88.34 +0.86 −0.68 | 0.323 +0.110 −0.163 | 11.15 +0.46 −0.49 | 5.255 +0.070 −0.061 | 229 +8 −8 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455693.30755 ± 0.00465, P 7.9741559 ± 0.0000881 d, 210 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.400 +0.053 −0.047 g/cm³, every a/R★ from it): Rp/R★ 0.01470 +0.00041 −0.00046, i 88.03 +0.83 −0.59°, b 0.379 +0.094 −0.153, a/R★ 11.03 +0.47 −0.45.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 14850 m/s, mass < 167.2 M Jup (95%), e held.

![Kepler-524 b folded, Kepler](figures/Kepler-524_b_kepler_fold.svg)

## Kepler-524 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 159 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 635 | folded (SNR 14.1) | — | 0.00711 +0.00034 −0.00037 | 86.80 +2.24 −2.21 | 0.237 +0.154 −0.164 | 4.18 +0.15 −0.16 | 3.382 +0.143 −0.149 | 51 +5 −5 | ok, 313 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 678 transits folded at one period: T0 2455694.24334 ± 0.00294, P 1.8889822 ± 0.0000132 d, 46.2 ppm in the fold.

Kepler fit: 313 of 625 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.400 +0.053 −0.047 g/cm³, every a/R★ from it): Rp/R★ 0.00787 +0.00062 −0.00069, i 86.47 +2.31 −2.98°, b 0.264 +0.205 −0.174, a/R★ 4.22 +0.18 −0.17.

**Transits and velocities in one fit** (8 velocities: Gaia RVS, 8): the sets are too coarse for this planet: K < 17020 m/s, mass < 119.4 M Jup (95%), e held.

![Kepler-524 c folded, Kepler](figures/Kepler-524_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-524 b, Kepler-524 c subtracted; 125,495 points over 1900.97 d, white noise 8136 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.9. Listed: 81.7808 d (130600 ppm, SNR 33.67, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.96843 d | 380900 | 0.338 | 48.74 | 1 | threshold (1 transit with data) |
| 97.0177 d | 330900 | 0.338 | 45.5 | 0 | threshold (0 transits with data) |
| 95.82659 d | 155100 | 0.338 | 37.22 | 1 | threshold (1 transit with data) |
| 89.09585 d | 201700 | 0.473 | 35.34 | 1 | threshold (1 transit with data) |
| 83.98619 d | 87520 | 0.338 | 34.41 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-524 b, Kepler-524 c subtracted; 220,878 points over 1459.45 d, white noise 193.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.771835 d | 81.83 | 1.04 | 6.107 | 23 | alias |
| 4.574419 d | 57.78 | 0.875 | 5.711 | 25 | alias |
| 0.6553636 d | 37.06 | 0.3 | 5.682 | 176 | alias |
| 1.751909 d | 52.67 | 0.379 | 5.525 | 65 | alias |
| 3.257254 d | 39.96 | 1.13 | 5.38 | 133 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-524 b, Kepler-524 c subtracted; 346,406 points over 5619.82 d, white noise 197.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 45.96821 d | 100.8 | 2.43 | 5.239 | 33 | alias |
| 62.46143 d | 102.9 | 3.03 | 5.227 | 26 | alias |
| 69.90348 d | 71.52 | 6.6 | 5.004 | 21 | alias |
| 48.89903 d | 69.44 | 4.58 | 4.832 | 30 | alias (one transit deviates (epoch 19, 3.8σ; another planet's transit or a gap's edge?)) |
| 34.54332 d | 78.98 | 1.88 | 4.151 | 44 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

