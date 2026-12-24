# Kepler-152

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158387462 | 4 | 2 min | 68,291 | 2460313 to 2460533 |
| Kepler | kplr006508221 | 18 | 29 min, 59 s | 327,057 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 17.01 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 14.87 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-152 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | 57 | 3.71 | 0.03637 +0.00048 −0.00051 | 89.50 +0.25 −0.17 | 0.320 +0.095 −0.154 | 36.76 +1.40 −1.40 | 3.729 +0.032 −0.030 | 1323 +36 −37 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 57 times over 3.9 yr; T0 2455637.913554 ± 0.000324, P 18.20796107 ± 1.6e-5 d; χ²ᵣ 0.8746, scatter 3.717 min (median error 3.71 min). No flag.

No period stands out in the O − C.

Period change (not significant): 16.9 ± 2740 ms/yr (ΔBIC 4.043).

![O − C of Kepler-152 b](figures/Kepler-152_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.858 +0.296 −0.285 g/cm³, every a/R★ from it): Rp/R★ 0.03645 +0.00046 −0.00043, i 89.50 +0.20 −0.16°, b 0.323 +0.086 −0.123, a/R★ 36.86 +1.23 −1.27.

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the sets are too coarse for this planet: K < 18990 m/s, mass < 244.5 M Jup (95%), e held.

![Kepler-152 b folded, Kepler](figures/Kepler-152_b_kepler_fold.svg)

## Kepler-152 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | 13 | 5.51 | 0.03441 +0.00064 −0.00065 | 89.56 +0.02 −0.03 | 0.802 +0.019 −0.020 | 104.92 +3.66 −3.85 | 4.195 +0.088 −0.080 | 1184 +44 −45 | ok, 13 windows |

**All missions on one line:** 13 times over 3.9 yr; T0 2455604.566536 ± 0.001060, P 88.25544990 ± 2.4e-4 d; χ²ᵣ 1.03, scatter 5.627 min (median error 5.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): 27500 ± 41900 ms/yr (ΔBIC 2.121).

![O − C of Kepler-152 c](figures/Kepler-152_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.858 +0.296 −0.285 g/cm³, every a/R★ from it): Rp/R★ 0.03442 +0.00055 −0.00053, i 89.57 +0.02 −0.02°, b 0.800 +0.018 −0.016, a/R★ 105.58 +3.52 −3.64.

**Transits and velocities in one fit** (6 velocities: Gaia RVS, 6): the sets are too coarse for this planet: K < 20050 m/s, mass < 517.4 M Jup (95%), e held.

![Kepler-152 c folded, Kepler](figures/Kepler-152_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-152 b, Kepler-152 c subtracted; 67,909 points over 220.272 d, white noise 14610 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.67684 d | 25370 | 0.708 | 7.759 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 6.5σ; another planet's transit or a gap's edge?)) |
| 7.193306 d | 13850 | 0.41 | 6.622 | 9 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 15.7) |
| 0.6119365 d | 3512 | 0.32 | 6.587 | 158 | candidate (inconsistent depths: χ²/dof 3.6) |
| 14.55121 d | 12230 | 1.03 | 6.445 | 5 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 6.3σ; another planet's transit or a gap's edge?)) |
| 27.2352 d | 14810 | 0.694 | 6.352 | 3 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 0, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (7333 and 23603 ppm): an eclipsing binary at 54.4704 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-152 b, Kepler-152 c subtracted; 326,200 points over 1459.45 d, white noise 203.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.74773 d | 99.18 | 1.66 | 8.664 | 112 | threshold |
| 85.19536 d | 280.8 | 1.34 | 7.557 | 11 | unstable (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 10.1) |
| 49.34093 d | 193.1 | 1.43 | 7.085 | 22 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 17, 9.4σ; another planet's transit or a gap's edge?)) |
| 19.4956 d | 136.7 | 1.13 | 6.955 | 24 | alias |
| 72.34572 d | 199.1 | 2.16 | 6.946 | 14 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 13, 6.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-152 b, Kepler-152 c subtracted; 394,185 points over 5568.63 d, white noise 206 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.20053 d | 226.7 | 1.86 | 6.967 | 14 | residue (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 10, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 81.68362 d | 259.5 | 1.08 | 6.435 | 6 | unstable (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 11, 5.2σ; another planet's transit or a gap's edge?)) |
| 80.13262 d | 335.1 | 0.591 | 6.257 | 4 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 44.1; odd/even depths differ by 6.4σ; odd/even depths differ by 4.7σ (54 and 558 ppm): an eclipsing binary at 160.2652 d?) |
| 69.0459 d | 202.8 | 1.47 | 6.228 | 16 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 12, 8.7σ; another planet's transit or a gap's edge?)) |
| 67.84323 d | 223.4 | 1.14 | 6.077 | 12 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 12, 9.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

