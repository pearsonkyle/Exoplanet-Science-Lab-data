# Kepler-1197

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63004645 | 2 | 2 min | 36,203 | 2460507 to 2460559 |
| Kepler | kplr007033233 | 18 | 29 min, 59 s | 214,787 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 22.36 ppt. ZTF g: no period in 17 seasons, rms beyond its errors 6 mmag (an upper bound). ZTF r: no period in 18 seasons, rms beyond its errors 6.501 mmag (an upper bound).

## Kepler-1197 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 536 | folded (SNR 20.5) | — | 0.01707 +0.00060 −0.00064 | 84.99 +0.34 −0.34 | 0.782 +0.030 −0.030 | 8.94 +0.34 −0.32 | 1.136 +0.044 −0.050 | 291 +21 −21 | ok, 527 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 574 transits folded at one period: T0 2455695.24671 ± 0.000948, P 2.0323184 ± 0.00000457 d, 229 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1197 b folded, Kepler](figures/Kepler-1197_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1197 b subtracted; 36,042 points over 52.6537 d, white noise 20270 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.093477 d | 9746 | 0.406 | 5.301 | 16 | candidate |
| 0.5891685 d | 5092 | 0.232 | 4.855 | 86 | candidate |
| 3.828617 d | 4879 | 1.48 | 4.802 | 14 | candidate |
| 1.814791 d | 8637 | 0.238 | 4.765 | 28 | candidate |
| 1.913619 d | 6768 | 0.407 | 4.7 | 26 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1197 b subtracted; 214,009 points over 1459.46 d, white noise 347.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.27976 d | 140.9 | 6.36 | 10.17 | 61 | threshold (inconsistent depths: χ²/dof 3.3; secondary eclipse at phase 0.109, 75% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |
| 36.56548 d | 185 | 6.28 | 8.966 | 29 | alias (inconsistent depths: χ²/dof 2.8) |
| 9.140249 d | 81.69 | 5.05 | 7.363 | 124 | alias (inconsistent depths: χ²/dof 2.0; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (14 and 150 ppm): an eclipsing binary at 18.2805 d?) |
| 3.652921 d | 60.46 | 3.72 | 7.212 | 305 | threshold (inconsistent depths: χ²/dof 2.3) |
| 1.076951 d | 36.8 | 2.49 | 6.462 | 1024 | variability (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1197 b subtracted; 250,051 points over 5594.69 d, white noise 349 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.40098 d | 165.1 | 8.29 | 7.329 | 18 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 8.2) |
| 32.97574 d | 199.5 | 2.69 | 6.636 | 36 | alias (inconsistent depths: χ²/dof 9.1) |
| 37.56187 d | 178 | 3.17 | 6.253 | 33 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 26, 11.8σ; another planet's transit or a gap's edge?)) |
| 30.91437 d | 254.8 | 1.21 | 5.749 | 22 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 47, 15.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.6σ (487 and 75 ppm): an eclipsing binary at 61.8287 d?) |
| 21.86939 d | 266.6 | 0.695 | 5.609 | 9 | alias (one transit deviates (epoch 45, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

