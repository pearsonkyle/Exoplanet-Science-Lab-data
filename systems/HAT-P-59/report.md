# HAT-P-59

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229400092 | 39 | 30 min, 2 min, 10 min | 482,557 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 38 sectors; 5-95 % range 1.85 ppt. ZTF: none (south of its sky, or too bright).

## HAT-P-59 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 208 | 205 | 1.26 | 0.10344 +0.00047 −0.00047 | 85.44 +0.11 −0.11 | 0.805 +0.008 −0.009 | 10.12 +0.13 −0.13 | 2.373 +0.011 −0.012 | 10699 +97 −97 | ok, 103 windows |

TESS fit: 103 of 205 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 205 times over 5.4 yr; T0 2459836.282584 ± 0.000064, P 4.14197939 ± 4.4e-7 d; χ²ᵣ 0.8262, scatter 2.718 min (median error 1.26 min). No flag.

No period stands out in the O − C.

Period change (not significant): 77.27 ± 50.2 ms/yr (ΔBIC 2.951).

![O − C of HAT-P-59 b](figures/HAT-P-59_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1030 m/s, mass < 8.239 M Jup (95%), e held. The catalogue: K 192.6 m/s, 1.54 M Jup, e 0.03.

![HAT-P-59 b folded, TESS](figures/HAT-P-59_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-59 b subtracted; 480,218 points over 1979.4 d, white noise 1867 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.22154 d | 1037 | 4.11 | 13.61 | 8 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 55.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.1σ (283 and 1431 ppm): an eclipsing binary at 170.4431 d?) |
| 82.50719 d | 828.5 | 4.3 | 12.61 | 10 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 54.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 9.2σ (193 and 1407 ppm): an eclipsing binary at 165.0144 d?) |
| 60.79815 d | 570.4 | 4.64 | 10.37 | 13 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 57.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.5σ; odd/even depths differ by 13.6σ (1755 and 103 ppm): an eclipsing binary at 121.5963 d?) |
| 36.47981 d | 390.1 | 4.8 | 10.25 | 24 | alias (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 152.1; odd/even depths differ by 9.3σ; odd/even depths differ by 9.2σ (811 and 99 ppm): an eclipsing binary at 72.9596 d?) |
| 66.04095 d | 495.3 | 4.77 | 9.548 | 13 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 57.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.1σ (876 and 123 ppm): an eclipsing binary at 132.0819 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

