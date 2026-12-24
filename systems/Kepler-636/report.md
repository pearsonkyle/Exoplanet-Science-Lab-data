# Kepler-636

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138297607 | 9 | 30 min, 10 min, 2 min | 88,754 | 2458683 to 2460559 |
| Kepler | kplr005796675 | 17 | 29 min, 59 s | 206,883 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 22.77 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 15.73 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 28.46 mmag (an upper bound).

## Kepler-636 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 64 | 1.66 | 0.05444 +0.00042 −0.00034 | 88.80 +0.05 −0.07 | 0.692 +0.020 −0.017 | 32.89 +0.70 −0.83 | 2.973 +0.015 −0.016 | 2964 +46 −37 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 64 times over 3.9 yr; T0 2455723.309065 ± 0.000252, P 16.08066070 ± 9.5e-6 d; χ²ᵣ 3.465, scatter 5.166 min (median error 1.66 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1068 ± 1720 ms/yr (ΔBIC 2.824).

![O − C of Kepler-636 b](figures/Kepler-636_b_oc.svg)

**Velocities:** no velocities.

![Kepler-636 b folded, Kepler](figures/Kepler-636_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-636 b subtracted; 88,240 points over 1875.84 d, white noise 13180 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Listed: 91.53996 d (40150 ppm, SNR 12.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.32521 d | 41180 | 2.28 | 12.85 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 91.53996 d | 40150 | 1.92 | 12.68 | 2 | threshold (single event: one transit carries 86% of the SNR²) |
| 84.88732 d | 33420 | 2.69 | 12.34 | 3 | alias (single event: one transit carries 88% of the SNR²) |
| 82.12185 d | 32260 | 1.92 | 11.93 | 3 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 13, -2.8σ; another planet's transit or a gap's edge?)) |
| 96.56445 d | 35650 | 1.92 | 11.78 | 2 | alias (single event: one transit carries 93% of the SNR²; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (19700 and 40965 ppm): an eclipsing binary at 193.1289 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-636 b subtracted; 206,083 points over 1459.45 d, white noise 158.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.55074 d | 240.3 | 2.48 | 10.24 | 14 | threshold (inconsistent depths: χ²/dof 11.7) |
| 99.50253 d | 152.6 | 4.19 | 8.516 | 13 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 13.4) |
| 74.82177 d | 127.7 | 4.31 | 8.097 | 16 | candidate (inconsistent depths: χ²/dof 5.0) |
| 80.38046 d | 128.8 | 4.41 | 7.833 | 14 | candidate (one transit deviates (epoch 3, -2.9σ; another planet's transit or a gap's edge?)) |
| 29.51718 d | 115.3 | 2.19 | 7.732 | 41 | alias (inconsistent depths: χ²/dof 5.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-636 b subtracted; 294,366 points over 5594.69 d, white noise 161.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.76786 d | 260.5 | 0.839 | 8.458 | 7 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 12, 13.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 4.0σ (147 and 394 ppm): an eclipsing binary at 99.5357 d?) |
| 33.26979 d | 163.9 | 0.939 | 6.47 | 10 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 18, 16.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ) |
| 27.96515 d | 68.13 | 3.66 | 6.103 | 55 | alias (inconsistent depths: χ²/dof 3.8) |
| 42.55314 d | 50.9 | 7.14 | 5.551 | 34 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 7.3) |
| 43.11413 d | 59.63 | 5.38 | 5.527 | 34 | candidate (inconsistent depths: χ²/dof 3.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

