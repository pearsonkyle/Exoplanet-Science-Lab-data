# TOI-712

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 150151262 | 32 | 2 min, 10 min, 3 min | 524,265 | 2458386 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 11.78 d in 20 of 31 sectors; 5-95 % range 4.894 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **11.78 d** (TESS).

## TOI-712 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 78 | folded (SNR 32.1) | — | 0.03143 +0.00067 −0.00062 | 88.19 +0.11 −0.10 | 0.799 +0.019 −0.022 | 25.37 +0.95 −0.86 | 1.870 +0.034 −0.030 | 988 +42 −39 | ok, 78 windows |

TESS: too shallow to time transit by transit; all 104 transits folded at one period: T0 2459719.93839 ± 0.00143, P 9.5313801 ± 0.0000178 d, 817 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (TESS; one stellar density, 3.429 +0.236 −0.272 g/cm³, every a/R★ from it): Rp/R★ 0.03112 +0.00101 −0.00102, i 88.18 +0.07 −0.08°, b 0.811 +0.018 −0.020, a/R★ 25.44 +0.57 −0.69.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 280.4 m/s, mass < 1.961 M Jup (95%), e held.

![TOI-712 b folded, TESS](figures/TOI-712_b_tess_fold.svg)

## TOI-712 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 13 | 4.79 | 0.03902 +0.00052 −0.00058 | 89.88 +0.08 −0.10 | 0.147 +0.123 −0.102 | 77.11 +1.27 −1.70 | 4.838 +0.058 −0.049 | 1523 +41 −45 | ok, 13 windows |

**All missions on one line:** 13 times over 7.1 yr; T0 2459773.584112 ± 0.001960, P 51.69926942 ± 1.2e-4 d; χ²ᵣ 4.256, scatter 10.1 min (median error 4.79 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 681 ± 10100 ms/yr (ΔBIC 2.545).

![O − C of TOI-712 c](figures/TOI-712_c_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 3.429 +0.236 −0.272 g/cm³, every a/R★ from it): Rp/R★ 0.03950 +0.00069 −0.00065, i 89.72 +0.05 −0.05°, b 0.383 +0.058 −0.070, a/R★ 78.54 +1.76 −2.13.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 318 m/s, mass < 4.745 M Jup (95%), e held.

![TOI-712 c folded, TESS](figures/TOI-712_c_tess_fold.svg)

## TOI-712 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 11.3 | 0.03472 +0.00071 −0.00068 | 89.92 +0.06 −0.07 | 0.138 +0.123 −0.100 | 106.83 +1.90 −2.27 | 5.965 +0.081 −0.091 | 1205 +50 −47 | ok, 9 windows |

**All missions on one line:** 9 times over 7.2 yr; T0 2460422.171768 ± 0.003910, P 84.83891037 ± 3.8e-4 d; χ²ᵣ 6.029, scatter 38.08 min (median error 11.3 min). Flags: excess scatter.

Period change (not significant): -3031 ± 49500 ms/yr (ΔBIC 2.175).

![O − C of TOI-712 d](figures/TOI-712_d_oc.svg)

**All 3 planets of the star in one fit** (TESS; one stellar density, 3.429 +0.236 −0.272 g/cm³, every a/R★ from it): Rp/R★ 0.03531 +0.00082 −0.00092, i 89.90 +0.06 −0.07°, b 0.186 +0.124 −0.124, a/R★ 109.27 +2.45 −2.97.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 327 m/s, mass < 5.701 M Jup (95%), e held.

![TOI-712 d folded, TESS](figures/TOI-712_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-712 b, TOI-712 c, TOI-712 d, TOI-712.03 subtracted; 522,040 points over 2659.9 d, white noise 1001 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.30262 d | 465.9 | 5.62 | 13.79 | 12 | residue (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 43.8; odd/even depths differ by 8.0σ; odd/even depths differ by 8.0σ (715 and 169 ppm): an eclipsing binary at 158.6052 d?) |
| 53.4055 d | 287.8 | 8.7 | 13.63 | 18 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 44.4; odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (422 and 193 ppm): an eclipsing binary at 106.8110 d?) |
| 49.93766 d | 381.3 | 6.67 | 13.59 | 14 | residue (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 78.2; odd/even depths differ by 6.8σ; odd/even depths differ by 6.3σ (184 and 542 ppm): an eclipsing binary at 99.8753 d?) |
| 71.61875 d | 1038 | 1.66 | 13 | 8 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 46.6; odd/even depths differ by 9.3σ; odd/even depths differ by 9.2σ (1790 and 314 ppm): an eclipsing binary at 143.2375 d?) |
| 92.87058 d | 655.1 | 3.97 | 12.99 | 10 | residue (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 47.2; odd/even depths differ by 8.4σ; odd/even depths differ by 8.0σ (1046 and 248 ppm): an eclipsing binary at 185.7412 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

