# HD 135694

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 232540264 | 18 | 2 min | 291,999 | 2458683 to 2460584 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 18 sectors; 5-95 % range 0.4714 ppt. ZTF: none (south of its sky, or too bright).

## HD 135694 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | 26 | 5.66 | 0.02250 +0.00031 −0.00035 | 88.93 +0.27 −0.24 | 0.473 +0.076 −0.099 | 25.24 +1.28 −1.27 | 4.373 +0.031 −0.030 | 506 +14 −16 | ok, 26 windows |

**All missions on one line:** 26 times over 5.2 yr; T0 2459515.668745 ± 0.000854, P 15.92343900 ± 2.0e-5 d; χ²ᵣ 1.572, scatter 7.568 min (median error 5.66 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2904 ± 2580 ms/yr (ΔBIC 1.261).

![O − C of HD 135694 b](figures/HD_135694_b_oc.svg)

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 198.4 m/s, mass < 2.591 M Jup (95%), e held. The catalogue: K 1.66 m/s, 0.01919275 M Jup, e 0.

![HD 135694 b folded, TESS](figures/HD_135694_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 135694 b subtracted; 290,713 points over 1900.98 d, white noise 481.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.19182 d | 120.3 | 4.31 | 5.895 | 6 | candidate (single event: one transit carries 65% of the SNR²) |
| 81.50062 d | 163.5 | 6.64 | 5.816 | 2 | candidate (single event: one transit carries 91% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (82 and 256 ppm): an eclipsing binary at 163.0012 d?) |
| 68.8436 d | 94.75 | 5.27 | 4.815 | 5 | candidate |
| 28.82652 d | 72.15 | 2.79 | 4.637 | 16 | alias |
| 43.80386 d | 97.38 | 3.2 | 4.51 | 8 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 7.1) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

