# Kepler-196

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164828012 | 7 | 2 min | 123,524 | 2459391 to 2460533 |
| Kepler | kplr006587002 | 20 | 29 min, 59 s | 519,168 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 9.167 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 23.6 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-196 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 44 | folded (SNR 39.9) | — | 0.02415 +0.00037 −0.00038 | 88.95 +0.08 −0.08 | 0.693 +0.027 −0.034 | 38.04 +1.33 −1.37 | 3.147 +0.049 −0.052 | 583 +18 −18 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455669.89675 ± 0.00268, P 20.7399700 ± 0.000135 d, 517 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.415 +0.234 −0.219 g/cm³, every a/R★ from it): Rp/R★ 0.02426 +0.00051 −0.00044, i 88.94 +0.07 −0.07°, b 0.700 +0.024 −0.030, a/R★ 38.01 +1.19 −1.18.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 8906 m/s, mass < 115.8 M Jup (95%), e held.

![Kepler-196 b folded, Kepler](figures/Kepler-196_b_kepler_fold.svg)

## Kepler-196 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.14) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | 17 | 6.24 | 0.02702 +0.00042 −0.00046 | 89.63 +0.08 −0.07 | 0.427 +0.063 −0.082 | 66.39 +2.33 −2.27 | 5.093 +0.057 −0.047 | 730 +23 −25 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.14; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.6 yr; T0 2455666.117891 ± 0.001050, P 47.42772165 ± 1.3e-4 d; χ²ᵣ 0.9225, scatter 7.026 min (median error 6.24 min). No flag.

No period stands out in the O − C.

Period change (not significant): 13060 ± 20500 ms/yr (ΔBIC 2.427).

![O − C of Kepler-196 c](figures/Kepler-196_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.415 +0.234 −0.219 g/cm³, every a/R★ from it): Rp/R★ 0.02698 +0.00039 −0.00043, i 89.62 +0.07 −0.06°, b 0.438 +0.055 −0.070, a/R★ 65.98 +2.07 −2.05.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 8169 m/s, mass < 142.6 M Jup (95%), e held.

![Kepler-196 c folded, Kepler](figures/Kepler-196_c_kepler_fold.svg)

## Kepler-196 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 8 | 7.96 | 0.03289 +0.00160 −0.00148 | 89.57 +0.02 −0.02 | 0.920 +0.010 −0.010 | 123.24 +4.06 −3.92 | 3.547 +0.134 −0.118 | 1081 +107 −95 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.7 yr; T0 2455598.426410 ± 0.001980, P 122.08024792 ± 5.6e-4 d; χ²ᵣ 0.7358, scatter 6.302 min (median error 7.96 min). No flag.

Period change (not significant): 41890 ± 80800 ms/yr (ΔBIC 1.811).

![O − C of Kepler-196 d](figures/Kepler-196_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.415 +0.234 −0.219 g/cm³, every a/R★ from it): Rp/R★ 0.03086 +0.00104 −0.00108, i 89.57 +0.02 −0.02°, b 0.926 +0.008 −0.009, a/R★ 123.92 +3.88 −3.86.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 7845 m/s, mass < 193 M Jup (95%), e held.

![Kepler-196 d folded, Kepler](figures/Kepler-196_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-196 b, Kepler-196 c, Kepler-196 d subtracted; 123,035 points over 1142.48 d, white noise 9834 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.36638 d | 3510 | 1.03 | 6.408 | 14 | candidate |
| 2.577374 d | 1840 | 0.667 | 5.865 | 66 | candidate |
| 9.626781 d | 2776 | 1.07 | 5.812 | 18 | alias |
| 15.84849 d | 2852 | 1.26 | 5.513 | 13 | alias |
| 2.133118 d | 1604 | 0.573 | 5.316 | 83 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-196 b, Kepler-196 c, Kepler-196 d subtracted; 517,858 points over 1426.41 d, white noise 199.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.8139 d | 288.8 | 4.02 | 9.012 | 6 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 10, 11.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 4.4σ (68 and 389 ppm): an eclipsing binary at 185.6278 d?) |
| 64.26679 d | 315.4 | 1.39 | 8.939 | 12 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 14, 14.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (165 and 552 ppm): an eclipsing binary at 128.5336 d?) |
| 72.31461 d | 312.3 | 1.45 | 8.625 | 11 | candidate (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 22.3) |
| 85.21737 d | 217.5 | 2.61 | 8.482 | 13 | alias (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 20.3) |
| 63.43348 d | 265.3 | 1.24 | 8.182 | 11 | alias (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 26.4; odd/even depths differ by 3.6σ; odd/even depths differ by 4.3σ (462 and 175 ppm): an eclipsing binary at 126.8670 d?; odd/even transits offset by 21.7 min (4.4σ): an eccentric eclipsing binary at 126.8670 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-196 b, Kepler-196 c, Kepler-196 d subtracted; 641,084 points over 5568.62 d, white noise 227.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.83454 d | 499.5 | 1.71 | 10.43 | 6 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 10, 12.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (182 and 630 ppm): an eclipsing binary at 185.6691 d?) |
| 71.60163 d | 293.1 | 1.69 | 9.597 | 18 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 20.7; odd/even transits offset by -37.0 min (4.4σ): an eccentric eclipsing binary at 143.2033 d?) |
| 85.21633 d | 219.5 | 2.61 | 8.568 | 17 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 15.8) |
| 73.29034 d | 174 | 2.48 | 7.064 | 16 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 13, 14.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (250 and 89 ppm): an eclipsing binary at 146.5807 d?) |
| 35.82979 d | 154.2 | 1.95 | 7.015 | 29 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 13.2; odd/even depths differ by 5.1σ; odd/even depths differ by 5.0σ (40 and 261 ppm): an eclipsing binary at 71.6596 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

