# Kepler-211

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 352007758 | 11 | 30 min, 2 min | 159,128 | 2458683 to 2460533 |
| Kepler | kplr007509886 | 17 | 29 min, 59 s | 133,614 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 7.164 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 8.528 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 4.232 mmag (an upper bound).

## Kepler-211 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 4.13) | — | — | — | — | — | — | — | not run |
| Kepler | 276 | folded (SNR 29.3) | — | 0.01416 +0.00040 −0.00040 | 88.18 +0.54 −0.40 | 0.425 +0.079 −0.115 | 13.40 +0.46 −0.43 | 2.175 +0.063 −0.060 | 201 +12 −11 | ok, 275 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 305 transits folded at one period: T0 2455689.26173 ± 0.00166, P 4.1385355 ± 0.0000161 d, 202 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.682 +0.277 −0.248 g/cm³, every a/R★ from it): Rp/R★ 0.01433 +0.00046 −0.00048, i 88.17 +0.52 −0.38°, b 0.429 +0.079 −0.115, a/R★ 13.44 +0.45 −0.43.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 4885 m/s, mass < 35.76 M Jup (95%), e held.

![Kepler-211 b folded, Kepler](figures/Kepler-211_b_kepler_fold.svg)

## Kepler-211 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 3.15) | — | — | — | — | — | — | — | not run |
| Kepler | 191 | folded (SNR 21.3) | — | 0.01473 +0.00046 −0.00045 | 87.77 +0.21 −0.20 | 0.671 +0.040 −0.050 | 17.19 +0.54 −0.56 | 2.048 +0.084 −0.077 | 217 +14 −13 | ok, 192 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 210 transits folded at one period: T0 2455688.16688 ± 0.00162, P 6.0404779 ± 0.000023 d, 188 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.682 +0.277 −0.248 g/cm³, every a/R★ from it): Rp/R★ 0.01469 +0.00040 −0.00047, i 87.80 +0.21 −0.19°, b 0.664 +0.046 −0.045, a/R★ 17.29 +0.58 −0.55.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 3425 m/s, mass < 28.39 M Jup (95%), e held.

![Kepler-211 c folded, Kepler](figures/Kepler-211_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-211 b, Kepler-211 c subtracted; 158,465 points over 1849.77 d, white noise 5271 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.01017 d | 6800 | 3.65 | 11.67 | 2 | alias (single event: one transit carries 88% of the SNR²; odd/even depths differ by 3.1σ (8594 and 4495 ppm): an eclipsing binary at 198.0203 d?) |
| 66.1432 d | 6110 | 2.39 | 11.63 | 2 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 16, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (3960 and 8659 ppm): an eclipsing binary at 132.2864 d?) |
| 83.80687 d | 7632 | 2.4 | 11.6 | 2 | alias (single event: one transit carries 89% of the SNR²) |
| 97.68155 d | 4550 | 3.96 | 11.11 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 7, -4.6σ; another planet's transit or a gap's edge?)) |
| 56.15028 d | 5409 | 2.84 | 10.92 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 19, 3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-211 b, Kepler-211 c subtracted; 133,022 points over 1470.43 d, white noise 128.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.37938 d | 307.1 | 7.63 | 19.82 | 29 | threshold (inconsistent depths: χ²/dof 26.2; odd/even depths differ by 3.7σ; odd/even depths differ by 3.6σ (365 and 252 ppm): an eclipsing binary at 82.7588 d?; secondary eclipse at phase 0.792, 77% of the transit's depth (SNR 15.1): a companion that bright is a star (eclipsing binary)) |
| 0.6570858 d | 39.2 | 5.7 | 18.38 | 1812 | threshold (inconsistent depths: χ²/dof 5.4) |
| 82.77342 d | 404.5 | 7.41 | 18.15 | 14 | alias (inconsistent depths: χ²/dof 25.8; secondary eclipse at phase 0.254, 92% of the transit's depth (SNR 16.8): a companion that bright is a star (eclipsing binary)) |
| 0.9627877 d | 42.05 | 7.65 | 17.53 | 1241 | threshold (inconsistent depths: χ²/dof 5.6) |
| 0.781085 d | 37.42 | 7.16 | 17.03 | 1535 | threshold (inconsistent depths: χ²/dof 5.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-211 b, Kepler-211 c subtracted; 291,525 points over 5579.6 d, white noise 133.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.37731 d | 320 | 6.89 | 22.99 | 33 | threshold (inconsistent depths: χ²/dof 29.0; odd/even depths differ by 3.7σ; odd/even depths differ by 3.4σ (370 and 275 ppm): an eclipsing binary at 82.7546 d?; secondary eclipse at phase 0.494, 71% of the transit's depth (SNR 15.9): a companion that bright is a star (eclipsing binary)) |
| 82.77405 d | 404.9 | 7.46 | 20.91 | 16 | threshold (inconsistent depths: χ²/dof 29.3; secondary eclipse at phase 0.253, 88% of the transit's depth (SNR 18.4): a companion that bright is a star (eclipsing binary)) |
| 0.6571182 d | 51.82 | 2.33 | 20.08 | 2210 | variability (inconsistent depths: χ²/dof 4.5) |
| 0.781059 d | 50.96 | 2.46 | 18.51 | 1865 | variability (inconsistent depths: χ²/dof 4.5) |
| 95.13005 d | 362.4 | 7.81 | 18.08 | 17 | threshold (inconsistent depths: χ²/dof 24.9; secondary eclipse at phase 0.687, 99% of the transit's depth (SNR 16.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

