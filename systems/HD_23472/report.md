# HD 23472

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 425997655 | 15 | 2 min | 251,811 | 2458325 to 2460988 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 15 sectors; 5-95 % range 0.5577 ppt. ZTF: none (south of its sky, or too bright).

## HD 23472 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 19 | 4.05 | 0.02700 +0.00045 −0.00042 | 88.76 +0.09 −0.09 | 0.696 +0.026 −0.029 | 34.36 +1.20 −1.15 | 2.772 +0.039 −0.033 | 729 +24 −23 | ok, 19 windows |

**All missions on one line:** 19 times over 7.2 yr; T0 2459473.691593 ± 0.000636, P 17.66713588 ± 1.1e-5 d; χ²ᵣ 1.21, scatter 4.502 min (median error 4.05 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1176 ± 1050 ms/yr (ΔBIC 1.44).

![O − C of HD 23472 b](figures/HD_23472_b_oc.svg)

**All 5 planets of the star in one fit** (TESS; one stellar density, 2.570 +0.253 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.02703 +0.00060 −0.00060, i 88.82 +0.07 −0.07°, b 0.721 +0.022 −0.027, a/R★ 34.87 +1.11 −0.98 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (150 velocities: HARPS pre-2015, 14; HARPS post-2015, 30; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 106; left out as too coarse for this planet: Gaia RVS, CORALIE14 CORALIE · DRS 3.3.12): K 1.82 +0.39 −0.41 m/s, mass 0.0173 +0.0039 −0.0041 M Jup (5.5 M⊕), e 0.206 +0.124 −0.123 (consistent with zero: under 0.386 at 95%). The catalogue: K 2.68 m/s, 0.02617765 M Jup, e 0.072. Also fitted as velocity signals: HD 23472 c (K 0.7 m/s), HD 23472 e (K 0.1 m/s), HD 23472 d (K 0.5 m/s), HD 23472 f (K 0.6 m/s).

![HD 23472 b folded, TESS](figures/HD_23472_b_tess_fold.svg)

## HD 23472 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 5.87 | 0.02600 +0.00059 −0.00059 | 89.08 +0.06 −0.05 | 0.776 +0.020 −0.025 | 48.77 +1.73 −1.69 | 3.124 +0.077 −0.067 | 676 +31 −30 | ok, 11 windows |

**All missions on one line:** 11 times over 7.1 yr; T0 2459591.800058 ± 0.001140, P 29.79751344 ± 3.2e-5 d; χ²ᵣ 0.8148, scatter 5.681 min (median error 5.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1610 ± 3440 ms/yr (ΔBIC 2.179).

![O − C of HD 23472 c](figures/HD_23472_c_oc.svg)

**All 5 planets of the star in one fit** (TESS; one stellar density, 2.570 +0.253 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.02568 +0.00068 −0.00062, i 89.11 +0.05 −0.05°, b 0.771 +0.019 −0.020, a/R★ 49.41 +1.57 −1.40 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (150 velocities: HARPS pre-2015, 14; HARPS post-2015, 30; ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 106; left out as too coarse for this planet: Gaia RVS, CORALIE14 CORALIE · DRS 3.3.12): the amplitude is not measured: K < 1.406 m/s, mass < 0.01458 M Jup (95%), e 0.414 +0.125 −0.174, ω 142.6 +21.5 −44.2°. The catalogue: K 0.92 m/s, 0.01072906 M Jup, e 0.063. Also fitted as velocity signals: HD 23472 b (K 1.8 m/s), HD 23472 e (K 0.1 m/s), HD 23472 d (K 0.5 m/s), HD 23472 f (K 0.7 m/s).

![HD 23472 c folded, TESS](figures/HD_23472_c_tess_fold.svg)

## HD 23472 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 92 | folded (SNR 12.9) | — | 0.01097 +0.00048 −0.00046 | 87.79 +0.47 −0.42 | 0.495 +0.078 −0.096 | 12.77 +0.51 −0.41 | 2.100 +0.073 −0.093 | 120 +11 −10 | ok, 91 windows |

TESS: too shallow to time transit by transit; all 113 transits folded at one period: T0 2459658.20843 ± 0.00164, P 3.9766775 ± 0.00000849 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (TESS; one stellar density, 2.570 +0.253 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.01120 +0.00182 −0.00162, i 86.95 +0.92 −0.64°, b 0.690 +0.140 −0.209, a/R★ 12.90 +0.41 −0.36 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (98 velocities: ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 98; left out as too coarse for this planet: HARPS pre-2015, Gaia RVS, CORALIE14 CORALIE · DRS 3.3.12, HARPS post-2015): the amplitude is not measured: K < 1.993 m/s, mass < 0.007869 M Jup (95%), e 0.343 +0.408 −0.241 (consistent with zero: under 0.855 at 95%). The catalogue: K 0.29 m/s, 0.00173049 M Jup, e 0.07. Also fitted as velocity signals: HD 23472 b (K 2.7 m/s), HD 23472 c (K 0.4 m/s), HD 23472 e (K 0.2 m/s), HD 23472 f (K 0.2 m/s).

![HD 23472 d folded, TESS](figures/HD_23472_d_tess_fold.svg)

## HD 23472 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | folded (SNR 16.2) | — | 0.01328 +0.00041 −0.00043 | 89.13 +0.45 −0.34 | 0.308 +0.109 −0.153 | 20.35 +0.69 −0.72 | 2.857 +0.060 −0.056 | 176 +11 −11 | ok, 48 windows |

TESS: too shallow to time transit by transit; all 59 transits folded at one period: T0 2459659.31985 ± 0.0025, P 7.9076396 ± 0.0000257 d, 163 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (TESS; one stellar density, 2.570 +0.253 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.01381 +0.00084 −0.00085, i 88.97 +0.52 −0.37°, b 0.366 +0.126 −0.178, a/R★ 20.41 +0.65 −0.58 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (102 velocities: ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 102; left out as too coarse for this planet: HARPS pre-2015, Gaia RVS, CORALIE14 CORALIE · DRS 3.3.12, HARPS post-2015): the amplitude is not measured: K < 1.34 m/s, mass < 0.005635 M Jup (95%), e 0.324 +0.484 −0.255 (consistent with zero: under 0.9 at 95%). The catalogue: K 0.3 m/s, 0.00226537 M Jup, e 0.07. Also fitted as velocity signals: HD 23472 b (K 3.0 m/s), HD 23472 c (K 0.7 m/s), HD 23472 d (K 0.5 m/s), HD 23472 f (K 0.4 m/s).

![HD 23472 e folded, TESS](figures/HD_23472_e_tess_fold.svg)

## HD 23472 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | folded (SNR 17.2) | — | 0.01592 +0.00054 −0.00058 | 88.86 +0.19 −0.17 | 0.535 +0.062 −0.077 | 26.96 +1.01 −0.96 | 2.984 +0.081 −0.106 | 253 +17 −18 | ok, 27 windows |

TESS: too shallow to time transit by transit; all 42 transits folded at one period: T0 2459661.43234 ± 0.00245, P 12.1622879 ± 0.0000387 d, 233 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (TESS; one stellar density, 2.570 +0.253 −0.211 g/cm³, every a/R★ from it): Rp/R★ 0.01554 +0.00083 −0.00086, i 88.99 +0.30 −0.21°, b 0.483 +0.086 −0.143, a/R★ 27.19 +0.86 −0.77 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (106 velocities: ESPRESSO19 SINGLEHR11 · DRS 3.3.10, 106; left out as too coarse for this planet: HARPS pre-2015, Gaia RVS, CORALIE14 CORALIE · DRS 3.3.12, HARPS post-2015): the amplitude is not measured: K < 0.9593 m/s, mass < 0.006671 M Jup (95%), e 0.184 +0.283 −0.115 (consistent with zero: under 0.797 at 95%). The catalogue: K 0.29 m/s, 0.00242269 M Jup, e 0.07. Also fitted as velocity signals: HD 23472 b (K 2.8 m/s), HD 23472 c (K 0.5 m/s), HD 23472 e (K 0.1 m/s), HD 23472 d (K 0.6 m/s).

![HD 23472 f folded, TESS](figures/HD_23472_f_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 23472 b, HD 23472 c, HD 23472 d, HD 23472 e, HD 23472 f subtracted; 250,687 points over 2662.95 d, white noise 528.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.54997 d | 215.4 | 5.7 | 8.443 | 4 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 1, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (286 and 61 ppm): an eclipsing binary at 177.0999 d?) |
| 68.11562 d | 157.8 | 6.02 | 8.351 | 6 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 20.2; odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (190 and 15 ppm): an eclipsing binary at 136.2312 d?) |
| 85.14313 d | 205.2 | 5.1 | 8.075 | 4 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 1, 7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.6σ (389 and 52 ppm): an eclipsing binary at 170.2863 d?) |
| 95.09351 d | 246.9 | 4.79 | 8.053 | 3 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 1, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.2σ (370 and 42 ppm): an eclipsing binary at 190.1870 d?) |
| 47.29763 d | 140.1 | 4.53 | 6.339 | 6 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 2, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (62 and 311 ppm): an eclipsing binary at 94.5953 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

