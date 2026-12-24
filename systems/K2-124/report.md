# K2-124

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 197221381 | 4 | 2 min | 62,708 | 2459500 to 2460286 |
| K2 | ktwo212154564 | 3 | 29 min, 59 s | 189,488 | 2457140 to 2458302 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 17.56 ppt. ZTF g: no period in 7 seasons, rms beyond its errors 17.51 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 10.95 mmag (an upper bound).

## K2-124 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 7.74) | — | 0.41400 +0.24262 −0.20482 | 87.15 +0.52 −0.58 | 1.293 +0.256 −0.232 | 26.02 +1.27 −1.20 | 1.097 +0.072 −0.064 | 171393 +259756 −127640 | ok, 15 windows |
| K2 | 32 | 31 | 2.57 | 0.07294 +0.00100 −0.00108 | 88.66 +0.15 −0.14 | 0.640 +0.039 −0.048 | 26.49 +1.14 −1.07 | 1.649 +0.024 −0.021 | 5320 +147 −157 | ok, 31 windows |

TESS: too shallow to time transit by transit; all 18 transits folded at one period: T0 2459893.63843 ± 0.00107, P 6.4136063 ± 0.0000302 d, 9150 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 31 times over 3.2 yr; T0 2458052.923787 ± 0.000391, P 6.41367602 ± 6.7e-6 d; χ²ᵣ 1.883, scatter 6.666 min (median error 2.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5884 ± 2420 ms/yr (ΔBIC -7.709).

![O − C of K2-124 b](figures/K2-124_b_oc.svg)

**Transits and velocities in one fit** (17 velocities: Gaia RVS, 17): the sets are too coarse for this planet: K < 71350 m/s, mass < 635.9 M Jup (95%); the velocities vary far beyond what the planet can cause (another star, or the sets' own noise), e held.

![K2-124 b folded, TESS](figures/K2-124_b_tess_fold.svg)

![K2-124 b folded, K2](figures/K2-124_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-124 b subtracted; 62,493 points over 785.184 d, white noise 19570 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.56008 d | 15850 | 0.628 | 6.139 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 3.263996 d | 7317 | 0.358 | 5.784 | 29 | candidate |
| 7.484575 d | 9358 | 0.471 | 5.582 | 12 | candidate |
| 1.05945 d | 5115 | 0.228 | 5.502 | 83 | candidate |
| 4.785803 d | 3102 | 3.2 | 5.482 | 16 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-124 b subtracted; 188,742 points over 1162.71 d, white noise 3407 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.04671 d | 7608 | 2.43 | 20.62 | 2 | threshold (single event: one transit carries 65% of the SNR²) |
| 76.55027 d | 11100 | 0.945 | 19.44 | 2 | candidate (single event: one transit carries 58% of the SNR²; secondary eclipse at phase 0.509, 56% of the transit's depth (SNR 14.5): a companion that bright is a star (eclipsing binary)) |
| 48.02342 d | 4679 | 2.34 | 16.17 | 4 | candidate (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 56.7; odd/even depths differ by 12.8σ; odd/even depths differ by 12.3σ (714 and 7763 ppm): an eclipsing binary at 96.0468 d?) |
| 64.03301 d | 4227 | 2.47 | 15.89 | 4 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 57.5) |
| 99.61817 d | 5235 | 2.43 | 15.8 | 3 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 47.6; odd/even depths differ by 8.6σ; odd/even depths differ by 8.6σ (6999 and 645 ppm): an eclipsing binary at 199.2363 d?) |

![Periodogram, K2](figures/residual_k2.svg)

**TESS + K2:** K2-124 b subtracted; 251,235 points over 3145.89 d, white noise 18330 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.04914 d | 7571 | 2.4 | 32.01 | 3 | threshold (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 16.9; odd/even depths differ by 4.4σ) |
| 70.46245 d | 5359 | 2.89 | 25.83 | 4 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 16, 7.9σ; another planet's transit or a gap's edge?)) |
| 48.02323 d | 4599 | 2.34 | 25.02 | 6 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 85.8; odd/even depths differ by 19.9σ; odd/even depths differ by 19.0σ (716 and 7669 ppm): an eclipsing binary at 96.0465 d?) |
| 99.61763 d | 5239 | 2.43 | 24.76 | 3 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 114.4; odd/even depths differ by 13.4σ; odd/even depths differ by 13.4σ (7005 and 645 ppm): an eclipsing binary at 199.2353 d?) |
| 64.03321 d | 4168 | 2.49 | 24.75 | 6 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 89.5) |

![Periodogram, TESS + K2](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

