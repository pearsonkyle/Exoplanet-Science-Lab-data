# Kepler-603

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270948636 | 4 | 2 min | 73,796 | 2460313 to 2460559 |
| Kepler | kplr006786037 | 19 | 29 min, 59 s | 286,701 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 21.13 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 3.131 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 4.112 mmag (an upper bound).

## Kepler-603 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 27.1) | — | 0.01497 +0.00002 −0.00005 | 89.84 +0.12 −0.17 | 0.066 +0.065 −0.047 | 22.83 +0.61 −0.67 | 7.122 +0.198 −0.175 | 224 +1 −2 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455699.75811 ± 0.00577, P 21.0565180 ± 0.000288 d, 359 ppm in the fold.

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.437 +0.010 −0.017 g/cm³, every a/R★ from it): Rp/R★ 0.01492 +0.00006 −0.00012, i 89.60 +0.27 −0.27°, b 0.151 +0.100 −0.102, a/R★ 21.71 +0.16 −0.29. Kepler-603 c and Kepler-603 d alone give stellar densities 3.2σ apart (0.432 and 0.955 g/cm³): one of them may be eccentric, or not orbit this star.

**Velocities:** no velocities.

![Kepler-603 b folded, Kepler](figures/Kepler-603_b_kepler_fold.svg)

## Kepler-603 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.99) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | 9 | 3.18 | 0.05729 +0.00051 −0.00041 | 89.88 +0.09 −0.12 | 0.155 +0.137 −0.109 | 72.04 +0.89 −2.17 | 14.181 +0.075 −0.069 | 3282 +58 −47 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.99; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 3.2 yr; T0 2455718.997112 ± 0.007230, P 127.91095932 ± 2.5e-3 d; χ²ᵣ 80.02, scatter 25.14 min (median error 3.18 min). Flags: excess scatter.

Period change (not significant): 1428000 ± 574000 ms/yr (ΔBIC -493.7).

![O − C of Kepler-603 c](figures/Kepler-603_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.437 +0.010 −0.017 g/cm³, every a/R★ from it): Rp/R★ 0.05696 +0.00037 −0.00034, i 89.92 +0.05 −0.08°, b 0.100 +0.097 −0.067, a/R★ 72.30 +0.55 −0.96. Kepler-603 c and Kepler-603 d alone give stellar densities 3.2σ apart (0.432 and 0.955 g/cm³): one of them may be eccentric, or not orbit this star.

**Velocities:** no velocities.

![Kepler-603 c folded, Kepler](figures/Kepler-603_c_kepler_fold.svg)

## Kepler-603 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 15.6) | — | 0.01182 +0.00042 −0.00040 | 88.90 +0.78 −1.05 | 0.241 +0.202 −0.170 | 12.49 +0.60 −0.82 | 3.694 +0.123 −0.110 | 140 +10 −9 | ok, 186 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 204 transits folded at one period: T0 2455692.12634 ± 0.00321, P 6.2171912 ± 0.0000474 d, 134 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.437 +0.010 −0.017 g/cm³, every a/R★ from it): Rp/R★ 0.01132 +0.00096 −0.00100, i 86.99 +1.30 −0.79°, b 0.505 +0.129 −0.219, a/R★ 9.63 +0.07 −0.13. Kepler-603 c and Kepler-603 d alone give stellar densities 3.2σ apart (0.432 and 0.955 g/cm³): one of them may be eccentric, or not orbit this star.

**Velocities:** no velocities.

![Kepler-603 d folded, Kepler](figures/Kepler-603_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-603 b, Kepler-603 c, Kepler-603 d subtracted; 73,461 points over 246.344 d, white noise 22890 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.50985 d | 8970 | 1 | 5.463 | 8 | candidate |
| 1.694731 d | 3714 | 0.794 | 5.435 | 59 | candidate |
| 1.17589 d | 4105 | 0.406 | 5.299 | 89 | candidate |
| 2.15726 d | 4521 | 0.56 | 5.041 | 48 | candidate |
| 2.459488 d | 3085 | 1.34 | 5.037 | 43 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-603 b, Kepler-603 c, Kepler-603 d subtracted; 285,979 points over 1459.45 d, white noise 288.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.67. Listed: 80.12185 d (568.3 ppm, SNR 19.65, 10 transits); 97.31615 d (582.2 ppm, SNR 19.37, 10 transits); 76.60788 d (596.5 ppm, SNR 19.09, 11 transits); 93.69364 d (513.3 ppm, SNR 19.08, 13 transits); 86.43381 d (456.8 ppm, SNR 18.55, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.12185 d | 568.3 | 6.2 | 19.65 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 52.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.8σ; odd/even depths differ by 22.8σ (1398 and 50 ppm): an eclipsing binary at 160.2437 d?) |
| 97.31615 d | 582.2 | 6.1 | 19.37 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 52.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.1σ; odd/even depths differ by 17.2σ (1072 and 42 ppm): an eclipsing binary at 194.6323 d?) |
| 76.60788 d | 596.5 | 5.18 | 19.09 | 11 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 1, 48.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.0σ; odd/even depths differ by 18.1σ (1191 and 61 ppm): an eclipsing binary at 153.2158 d?) |
| 93.69364 d | 513.3 | 6.53 | 19.08 | 13 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 257.7; odd/even depths differ by 20.9σ; odd/even depths differ by 20.4σ (1134 and 38 ppm): an eclipsing binary at 187.3873 d?) |
| 86.43381 d | 456.8 | 6.36 | 18.55 | 14 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 238.8; odd/even depths differ by 13.9σ; odd/even depths differ by 14.0σ (814 and 127 ppm): an eclipsing binary at 172.8676 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-603 b, Kepler-603 c, Kepler-603 d subtracted; 359,422 points over 5594.69 d, white noise 290.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Listed: 97.31109 d (562.1 ppm, SNR 19.41, 12 transits); 76.60658 d (577.1 ppm, SNR 19.28, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.12064 d | 575 | 6.2 | 19.91 | 12 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 53.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.1σ; odd/even depths differ by 23.1σ (1414 and 46 ppm): an eclipsing binary at 160.2413 d?) |
| 97.31109 d | 562.1 | 6.61 | 19.41 | 12 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 52.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.7σ; odd/even depths differ by 16.8σ (1023 and 45 ppm): an eclipsing binary at 194.6222 d?) |
| 76.60658 d | 577.1 | 5.63 | 19.28 | 13 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 1, 50.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.8σ; odd/even depths differ by 19.1σ (1186 and 44 ppm): an eclipsing binary at 153.2132 d?) |
| 93.69401 d | 514.4 | 6.53 | 19.12 | 15 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 225.5; odd/even depths differ by 21.0σ; odd/even depths differ by 20.5σ (1143 and 37 ppm): an eclipsing binary at 187.3880 d?) |
| 95.80605 d | 458.6 | 6.58 | 18.32 | 14 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 244.9; odd/even depths differ by 17.8σ; odd/even depths differ by 17.4σ (922 and 51 ppm): an eclipsing binary at 191.6121 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

