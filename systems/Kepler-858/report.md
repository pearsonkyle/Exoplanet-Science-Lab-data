# Kepler-858

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299089652 | 17 | 30 min, 2 min, 3 min | 219,562 | 2458683 to 2460584 |
| Kepler | kplr012403119 | 20 | 29 min, 59 s | 328,717 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 10.44 d in 1 of 13 sectors (not reliable); over 10 d on a star of V 12.6: PDC may have taken part of it out; 5-95 % range 4.461 ppt. ZTF g: 9.635 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 8.696 mmag (an upper bound).

## Kepler-858 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 3 | 17.4 | 0.05154 +0.00165 −0.00166 | 89.90 +0.08 −0.09 | 0.145 +0.124 −0.106 | 78.27 +2.04 −2.05 | 7.699 +0.199 −0.207 | 2656 +173 −168 | ok, 3 windows |
| Kepler | 14 | 14 | 1.16 | 0.04930 +0.00019 −0.00017 | 89.92 +0.05 −0.07 | 0.101 +0.094 −0.070 | 75.59 +0.41 −1.04 | 8.035 +0.023 −0.021 | 2430 +18 −17 | ok, 14 windows |

**All missions on one line:** 17 times over 15.0 yr; T0 2455717.704837 ± 0.001490, P 76.13622318 ± 2.3e-4 d; χ²ᵣ 47.41, scatter 14.71 min (median error 1.16 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1050.9 d, half-amplitude 11.78 ± 0.462 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 3.41e-8.

![O − C of Kepler-858 b](figures/Kepler-858_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 14 transits, TESS 3 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.04931 +0.00020 −0.00017, i 89.92 +0.06 −0.07°, P 76.136192274 d (+3.3e-5 −3.2e-5), converged. Each mission alone: Kepler 0.0492977 ± 0.000179, TESS 0.051538 ± 0.00165 (1.35σ apart).

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 1393 m/s, mass < 28.07 M Jup (95%), e held.

**Long baseline:** 17 times over 15.01 yr (Kepler 14, TESS 3): dP/dt 610.4 ± 8360 ms/yr (ΔBIC 2.828). No flag.

![All published times of Kepler-858 b](figures/Kepler-858_b_baseline.svg)

![Kepler-858 b folded, TESS](figures/Kepler-858_b_tess_fold.svg)

![Kepler-858 b folded, Kepler](figures/Kepler-858_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-858 b subtracted; 218,194 points over 1900.97 d, white noise 3967 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.06096 d | 5483 | 2.74 | 13.63 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, -7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.4σ; odd/even depths differ by 10.4σ (871 and 9252 ppm): an eclipsing binary at 158.1219 d?) |
| 99.79972 d | 4278 | 4.78 | 13.32 | 3 | candidate |
| 89.82216 d | 3138 | 3.21 | 12.97 | 5 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.3σ (1378 and 3767 ppm): an eclipsing binary at 179.6443 d?) |
| 62.24032 d | 2420 | 3.06 | 12.17 | 6 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 39.4; odd/even depths differ by 10.3σ; odd/even depths differ by 10.4σ (875 and 5180 ppm): an eclipsing binary at 124.4806 d?) |
| 59.21879 d | 2542 | 2.81 | 11.23 | 8 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 33.6; odd/even depths differ by 8.7σ; odd/even depths differ by 8.7σ (650 and 4584 ppm): an eclipsing binary at 118.4376 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-858 b subtracted; 327,243 points over 1459.45 d, white noise 94.57 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.06683 d | 99.7 | 1.06 | 7.233 | 11 | residue (one transit deviates (epoch 7, 3.7σ; another planet's transit or a gap's edge?)) |
| 60.73145 d | 82.49 | 2.39 | 7.095 | 19 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 17, 9.0σ; another planet's transit or a gap's edge?)) |
| 79.93245 d | 81.17 | 3.35 | 7.088 | 14 | unstable (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 12.4) |
| 50.75594 d | 93.81 | 1.69 | 6.979 | 20 | residue |
| 68.71738 d | 78.17 | 2.48 | 6.801 | 19 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 15, 8.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-858 b subtracted; 545,557 points over 5619.82 d, white noise 474.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.71502 d | 105.3 | 1.7 | 7.675 | 24 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 15, 9.4σ; another planet's transit or a gap's edge?)) |
| 51.03017 d | 86.07 | 1.55 | 6.93 | 31 | alias |
| 90.99554 d | 95.68 | 3.2 | 6.897 | 15 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 11, 8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.6σ (138 and 36 ppm): an eclipsing binary at 181.9911 d?) |
| 65.31703 d | 66.01 | 3.67 | 6.781 | 25 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 16, 10.5σ; another planet's transit or a gap's edge?)) |
| 57.09373 d | 64.47 | 3.01 | 6.338 | 26 | residue (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 18, 10.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

