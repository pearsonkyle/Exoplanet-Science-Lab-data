# Kepler-553

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 264508613 | 3 | 2 min | 54,492 | 2460368 to 2460584 |
| Kepler | kplr010937029 | 19 | 29 min, 59 s | 469,404 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 16.42 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 3.255 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-553 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 5.23) | — | — | — | — | — | — | — | not run |
| Kepler | 241 | 240 | 3.77 | 0.04797 +0.00040 −0.00035 | 89.18 +0.55 −0.57 | 0.163 +0.107 −0.108 | 11.45 +0.13 −0.27 | 2.788 +0.014 −0.014 | 2301 +39 −34 | ok, 240 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.23; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 72 windows (the model integrates over the longer exposure).

**All missions on one line:** 240 times over 4.0 yr; T0 2455685.241172 ± 0.000153, P 4.03046728 ± 1.6e-6 d; χ²ᵣ 0.8039, scatter 3.644 min (median error 3.77 min). No flag.

No period stands out in the O − C.

Period change (not significant): -31.51 ± 246 ms/yr (ΔBIC 5.464).

![O − C of Kepler-553 b](figures/Kepler-553_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.053 +0.037 −0.037 g/cm³, every a/R★ from it): Rp/R★ 0.05002 +0.00050 −0.00051, i 86.77 +0.18 −0.17°, b 0.545 +0.023 −0.025, a/R★ 9.67 +0.11 −0.12 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-553 b folded, Kepler](figures/Kepler-553_b_kepler_fold.svg)

## Kepler-553 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 5 | 5 | 1.56 | 0.11818 +0.00058 −0.00062 | 89.83 +0.00 −0.00 | 0.763 +0.010 −0.010 | 212.48 +2.55 −2.68 | 12.203 +0.057 −0.063 | 13966 +137 −146 | ok, 5 windows |

**All missions on one line:** 5 times over 3.6 yr; T0 2455688.683606 ± 0.000498, P 328.23983451 ± 3.5e-4 d; χ²ᵣ 0.3842, scatter 0.7504 min (median error 1.56 min). No flag.

![O − C of Kepler-553 c](figures/Kepler-553_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.053 +0.037 −0.037 g/cm³, every a/R★ from it): Rp/R★ 0.11497 +0.00083 −0.00112, i 89.78 +0.01 −0.01°, b 0.699 +0.013 −0.015, a/R★ 181.69 +2.08 −2.16 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Velocities:** no velocities.

![Kepler-553 c folded, Kepler](figures/Kepler-553_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-553 b, Kepler-553 c subtracted; 54,248 points over 216.641 d, white noise 19750 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7899979 d | 3426 | 0.4 | 5.251 | 93 | candidate |
| 0.5845306 d | 2631 | 0.494 | 5.249 | 127 | candidate |
| 2.996649 d | 6499 | 0.433 | 5.186 | 24 | alias |
| 2.502163 d | 3908 | 0.911 | 5.137 | 30 | candidate |
| 1.405107 d | 4785 | 0.336 | 5.043 | 53 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-553 b, Kepler-553 c subtracted; 468,217 points over 1459.45 d, white noise 402.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.060003 d | 73.08 | 5.81 | 6.525 | 126 | residue (inconsistent depths: χ²/dof 1.8) |
| 12.89254 d | 113.8 | 2.76 | 5.625 | 81 | alias |
| 82.89754 d | 301.4 | 2.17 | 5.382 | 13 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 3, 5.0σ; another planet's transit or a gap's edge?)) |
| 1.70513 d | 60.94 | 1.11 | 5.157 | 279 | alias |
| 95.58132 d | 253.3 | 3.33 | 5.076 | 11 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-553 b, Kepler-553 c subtracted; 522,465 points over 5619.82 d, white noise 403.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.030106 d | 60.38 | 4.61 | 6.766 | 269 | residue (inconsistent depths: χ²/dof 1.8) |
| 8.060037 d | 73.33 | 5.81 | 6.547 | 136 | residue (inconsistent depths: χ²/dof 1.8) |
| 15.26043 d | 207.1 | 0.975 | 5.477 | 25 | candidate |
| 82.89724 d | 302 | 2.19 | 5.427 | 14 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 3, 4.9σ; another planet's transit or a gap's edge?)) |
| 50.78123 d | 264.6 | 1.58 | 5.248 | 23 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

