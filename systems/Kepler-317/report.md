# Kepler-317

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138890353 | 4 | 2 min | 73,161 | 2460313 to 2460559 |
| Kepler | kplr003967760 | 20 | 29 min, 59 s | 440,243 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 49.92 ppt. ZTF g: 15.42 d in 1 of 9 seasons (not reliable), rms beyond its errors 11.91 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 7.322 mmag (an upper bound).

## Kepler-317 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 3.85) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 17.9) | — | 0.01972 +0.00070 −0.00070 | 89.00 +0.62 −0.62 | 0.269 +0.147 −0.163 | 15.21 +0.59 −0.69 | 2.698 +0.111 −0.067 | 389 +28 −27 | ok, 180 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 197 transits folded at one period: T0 2455692.29149 ± 0.00237, P 5.5241620 ± 0.0000311 d, 376 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.036 +0.250 −0.209 g/cm³, every a/R★ from it): Rp/R★ 0.02163 +0.00102 −0.00105, i 89.23 +0.52 −0.63°, b 0.201 +0.159 −0.134, a/R★ 14.86 +0.59 −0.53.

**Velocities:** no velocities.

![Kepler-317 b folded, Kepler](figures/Kepler-317_b_kepler_fold.svg)

## Kepler-317 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 11) | — | 0.01652 +0.00073 −0.00076 | 89.39 +0.40 −0.43 | 0.214 +0.152 −0.141 | 20.20 +0.78 −0.72 | 3.271 +0.124 −0.137 | 273 +25 −25 | ok, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455695.04255 ± 0.00297, P 8.7751411 ± 0.0000619 d, 269 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.036 +0.250 −0.209 g/cm³, every a/R★ from it): Rp/R★ 0.01921 +0.00171 −0.00189, i 88.25 +0.60 −0.29°, b 0.619 +0.088 −0.206, a/R★ 20.24 +0.80 −0.72.

**Velocities:** no velocities.

![Kepler-317 c folded, Kepler](figures/Kepler-317_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-317 b, Kepler-317 c subtracted; 72,826 points over 246.345 d, white noise 54600 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6589638 d | 8290 | 0.43 | 6.266 | 154 | candidate |
| 5.323445 d | 13060 | 1.34 | 6.162 | 19 | residue |
| 2.465657 d | 7102 | 1.57 | 5.501 | 43 | candidate |
| 3.535854 d | 14470 | 0.535 | 5.243 | 29 | alias |
| 1.232271 d | 6108 | 1.05 | 5.193 | 82 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-317 b, Kepler-317 c subtracted; 439,136 points over 1459.46 d, white noise 617.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.62443 d | 278.4 | 7.3 | 7.002 | 18 | alias |
| 97.38234 d | 634.4 | 2.24 | 6.69 | 11 | candidate |
| 2.560693 d | 131 | 1.13 | 5.7 | 184 | alias (one transit deviates (epoch 429, 3.3σ; another planet's transit or a gap's edge?)) |
| 3.083811 d | 168.2 | 0.803 | 5.566 | 88 | alias (one transit deviates (epoch 446, -3.1σ; another planet's transit or a gap's edge?)) |
| 4.922645 d | 254.3 | 0.527 | 5.482 | 58 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-317 b, Kepler-317 c subtracted; 512,150 points over 5594.69 d, white noise 629.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.62483 d | 287.1 | 6.72 | 6.901 | 20 | alias |
| 89.12039 d | 377.1 | 4.73 | 6.327 | 13 | alias (inconsistent depths: χ²/dof 4.4) |
| 22.09805 d | 232.9 | 3.36 | 6.163 | 49 | residue (inconsistent depths: χ²/dof 2.4) |
| 35.98895 d | 405.2 | 1.48 | 5.673 | 31 | alias |
| 73.17687 d | 281.2 | 5.44 | 5.634 | 18 | alias (one transit deviates (epoch 14, 5.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

