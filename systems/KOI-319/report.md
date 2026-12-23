# KOI-319

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159303995 | 9 | 30 min, 10 min, 2 min | 77,675 | 2458683 to 2460533 |
| Kepler | kplr008684730 | 24 | 29 min, 59 s | 532,363 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.461 ppt. ZTF: none (south of its sky, or too bright).

## KOI-319 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 6 | 13 | 0.04619 +0.00199 −0.00187 | 88.28 +0.10 −0.11 | 0.886 +0.015 −0.016 | 29.49 +1.24 −1.39 | 6.661 +0.189 −0.198 | 2134 +187 −170 | ok, 6 windows |
| Kepler | 25 | 25 | 2.01 | 0.04691 +0.00044 −0.00049 | 88.19 +0.04 −0.04 | 0.909 +0.004 −0.005 | 28.85 +0.53 −0.50 | 6.353 +0.029 −0.034 | 2200 +42 −46 | ok, 25 windows |

**All missions on one line:** 31 times over 15.0 yr; T0 2455748.043930 ± 0.001110, P 46.15120900 ± 1.0e-4 d; χ²ᵣ 16.79, scatter 10.51 min (median error 2.12 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 307.06 d, half-amplitude 13.03 ± 0.641 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 5.23e-10.

![O − C of KOI-319 b](figures/KOI-319_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 25 transits, TESS 6 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.04698 +0.00041 −0.00039, i 88.20 +0.04 −0.04°, P 46.151210518 d (+2.4e-5 −2.6e-5), converged. Each mission alone: Kepler 0.0469061 ± 0.000465, TESS 0.0461913 ± 0.00193 (0.36σ apart).

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1721 m/s, mass < 37.07 M Jup (95%), e held.

**Long baseline:** 31 times over 15.04 yr (Kepler 25, TESS 6): dP/dt -908.8 ± 3020 ms/yr (ΔBIC 3.343). No flag.

![All published times of KOI-319 b](figures/KOI-319_b_baseline.svg)

![KOI-319 b folded, TESS](figures/KOI-319_b_tess_fold.svg)

![KOI-319 b folded, Kepler](figures/KOI-319_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-319 b subtracted; 77,215 points over 1849.75 d, white noise 1282 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.82409 d | 1493 | 6.51 | 6.763 | 3 | alias |
| 92.42634 d | 1521 | 5.99 | 6.623 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 70.15975 d | 925.6 | 5.99 | 6.186 | 3 | unstable |
| 87.69996 d | 1152 | 5.99 | 5.963 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 58.46664 d | 1152 | 5.99 | 5.963 | 2 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-319 b subtracted; 530,473 points over 1470.43 d, white noise 86.63 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.65296 d | 70.05 | 2.73 | 7.424 | 28 | residue (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 9.9) |
| 12.76438 d | 48.78 | 1.19 | 6.602 | 51 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 115, 17.6σ; another planet's transit or a gap's edge?)) |
| 3.24706 d | 27.97 | 0.889 | 6.445 | 105 | alias (one transit deviates (epoch 195, 3.4σ; another planet's transit or a gap's edge?)) |
| 70.26571 d | 50.17 | 8.66 | 6.421 | 16 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 20, 14.1σ; another planet's transit or a gap's edge?)) |
| 15.84607 d | 43.72 | 1.77 | 6.217 | 68 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 92, 14.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** KOI-319 b subtracted; 607,688 points over 5579.6 d, white noise 350.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.65273 d | 71.06 | 2.73 | 7.903 | 33 | residue (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 8.5) |
| 67.1383 d | 75.52 | 3.47 | 7.435 | 21 | unstable (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 21, 7.0σ; another planet's transit or a gap's edge?)) |
| 77.3655 d | 73.63 | 3.63 | 6.853 | 19 | unstable |
| 15.84639 d | 47.54 | 1.63 | 6.77 | 80 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 92, 19.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (26 and 71 ppm): an eclipsing binary at 31.6928 d?) |
| 70.26612 d | 49.99 | 8.66 | 6.682 | 19 | unstable (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 20, 16.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

