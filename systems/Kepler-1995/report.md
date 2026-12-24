# Kepler-1995

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164721823 | 3 | 2 min | 46,458 | 2460480 to 2460559 |
| Kepler | kplr009634821 | 21 | 29 min, 59 s | 529,763 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 25.89 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 10.77 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 5.09 mmag (an upper bound).

## Kepler-1995 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 14 | 13 | 4.75 | 0.04971 +0.00196 −0.00166 | 89.46 +0.03 −0.02 | 0.903 +0.009 −0.012 | 96.69 +4.39 −3.53 | 3.116 +0.097 −0.084 | 2471 +199 −163 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.0 yr; T0 2455828.059048 ± 0.001420, P 73.75764232 ± 2.9e-4 d; χ²ᵣ 2.121, scatter 7.361 min (median error 4.75 min). No flag.

No period stands out in the O − C.

Period change (not significant): -70270 ± 69500 ms/yr (ΔBIC 0.3961).

![O − C of Kepler-1995 b](figures/Kepler-1995_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1995 b folded, Kepler](figures/Kepler-1995_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1995 b subtracted; 46,188 points over 79.3177 d, white noise 25170 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.455471 d | 11760 | 0.546 | 5.711 | 12 | candidate |
| 19.74831 d | 6562 | 5.24 | 5.675 | 4 | candidate |
| 33.49737 d | 13990 | 2.01 | 5.586 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 0.6165772 d | 3859 | 0.56 | 5.562 | 103 | candidate |
| 3.070008 d | 6134 | 1.21 | 5.508 | 20 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1995 b subtracted; 528,541 points over 1238.54 d, white noise 394.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Listed: 5.477171 d (460 ppm, SNR 21.76, 158 transits); 8.562633 d (513.9 ppm, SNR 20.21, 114 transits); 42.81356 d (580.8 ppm, SNR 11.56, 25 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.477171 d | 460 | 1.35 | 21.76 | 158 | threshold (one transit deviates (epoch 45, -5.9σ; another planet's transit or a gap's edge?)) |
| 8.562633 d | 513.9 | 1.44 | 20.21 | 114 | threshold (one transit deviates (epoch 27, -3.5σ; another planet's transit or a gap's edge?)) |
| 10.95432 d | 477 | 1.39 | 16.09 | 80 | alias (one transit deviates (epoch 22, -5.9σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.500, 87% of the transit's depth (SNR 14.1): a companion that bright is a star (eclipsing binary)) |
| 2.738609 d | 231.1 | 1.47 | 16.07 | 376 | alias (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 14.3σ; odd/even depths differ by 14.2σ (31 and 439 ppm): an eclipsing binary at 5.4772 d?) |
| 17.12541 d | 545.5 | 1.36 | 14.9 | 50 | alias (secondary eclipse at phase 0.500, 93% of the transit's depth (SNR 13.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1995 b subtracted; 574,738 points over 5373.79 d, white noise 406.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.09. Listed: 5.477146 d (464.5 ppm, SNR 22.33, 162 transits); 8.562647 d (514.7 ppm, SNR 20.61, 125 transits); 42.8135 d (605.9 ppm, SNR 11.8, 26 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.477146 d | 464.5 | 1.35 | 22.33 | 162 | threshold (inconsistent depths: χ²/dof 1.6) |
| 8.562647 d | 514.7 | 1.44 | 20.61 | 125 | threshold (one transit deviates (epoch 27, -3.5σ; another planet's transit or a gap's edge?)) |
| 10.95435 d | 497.8 | 1.28 | 16.53 | 76 | alias (one transit deviates (epoch 22, -6.0σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.500, 90% of the transit's depth (SNR 14.9): a companion that bright is a star (eclipsing binary)) |
| 2.738599 d | 231.8 | 1.47 | 16.4 | 399 | alias (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 14.5σ; odd/even depths differ by 14.4σ (32 and 438 ppm): an eclipsing binary at 5.4772 d?) |
| 17.12535 d | 549.5 | 1.36 | 15.37 | 58 | alias (secondary eclipse at phase 0.500, 88% of the transit's depth (SNR 13.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

