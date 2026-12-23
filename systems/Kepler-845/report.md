# Kepler-845

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417676802 | 5 | 2 min | 80,168 | 2460313 to 2460559 |
| Kepler | kplr011401182 | 22 | 29 min, 59 s | 456,848 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 18.52 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 3.048 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-845 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 124 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 1374 | folded (SNR 88.8) | — | 0.02071 +0.00032 −0.00035 | 88.35 +1.09 −1.43 | 0.151 +0.124 −0.101 | 5.22 +0.09 −0.13 | 1.375 +0.021 −0.015 | 429 +14 −14 | ok, 457 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1467 transits folded at one period: T0 2455694.34842 ± 0.00119, P 0.9278597 ± 0.00000261 d, 448 ppm in the fold.

Kepler fit: 457 of 1371 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 24820 m/s, mass < 109.6 M Jup (95%), e held.

![Kepler-845 b folded, Kepler](figures/Kepler-845_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-845 b subtracted; 79,703 points over 246.343 d, white noise 15190 ppm; periods 0.5 to 76.599 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.510398 d | 2883 | 1.99 | 17.17 | 224 | threshold (inconsistent depths: χ²/dof 2.2; odd/even transits offset by -14.2 min (3.8σ): an eccentric eclipsing binary at 1.0208 d?; secondary eclipse at phase 0.352, 92% of the transit's depth (SNR 15.6): a companion that bright is a star (eclipsing binary)) |
| 0.6805078 d | 2913 | 2.18 | 15.69 | 164 | threshold (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.244, 85% of the transit's depth (SNR 13.5): a companion that bright is a star (eclipsing binary)) |
| 1.020749 d | 3193 | 2.16 | 14.32 | 114 | alias (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.162, 82% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 0.8506679 d | 2772 | 2.26 | 13.68 | 131 | unstable (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.203, 93% of the transit's depth (SNR 12.8): a companion that bright is a star (eclipsing binary)) |
| 1.190947 d | 3206 | 2.27 | 13.37 | 93 | threshold (inconsistent depths: χ²/dof 2.2; secondary eclipse at phase 0.278, 78% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-845 b subtracted; 455,867 points over 1459.45 d, white noise 263.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.49225 d | 258.2 | 2.5 | 7.439 | 14 | threshold (inconsistent depths: χ²/dof 5.2) |
| 77.4664 d | 314.2 | 1.4 | 7.313 | 13 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 12, 6.6σ; another planet's transit or a gap's edge?)) |
| 59.80423 d | 231.6 | 1.7 | 6.868 | 21 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 16, 8.5σ; another planet's transit or a gap's edge?)) |
| 14.91608 d | 72.45 | 3.25 | 6.02 | 88 | alias (one transit deviates (epoch 64, 8.1σ; another planet's transit or a gap's edge?)) |
| 0.8151277 d | 47.44 | 0.424 | 5.977 | 345 | alias (one transit deviates (epoch 907, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-845 b subtracted; 535,734 points over 5594.69 d, white noise 266 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.20812 d | 83.28 | 1.89 | 6.16 | 134 | alias |
| 1.530855 d | 30.51 | 1.09 | 4.412 | 393 | alias (inconsistent depths: χ²/dof 1.6) |
| 0.8509346 d | 33.56 | 0.467 | 4.24 | 460 | alias (one transit deviates (epoch 1030, 7.9σ; another planet's transit or a gap's edge?)) |
| 1.020277 d | 51.48 | 0.207 | 3.971 | 384 |  |
| 1.191273 d | 53.01 | 0.233 | 3.967 | 327 |  (inconsistent depths: χ²/dof 1.3) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

