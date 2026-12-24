# Kepler-140

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158487888 | 12 | 30 min, 10 min, 2 min | 85,463 | 2458683 to 2460559 |
| Kepler | kplr009881662 | 19 | 29 min, 59 s | 228,084 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 4.453 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 4.636 mmag (an upper bound).

## Kepler-140 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 92 | not recovered (fold SNR 4.42) | — | — | — | — | — | — | — | not run |
| Kepler | 369 | folded (SNR 52.5) | — | 0.01186 +0.00051 −0.00032 | 86.63 +2.25 −2.58 | 0.441 +0.215 −0.280 | 7.47 +0.73 −1.12 | 3.038 +0.056 −0.057 | 141 +12 −8 | ok, 383 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 418 transits folded at one period: T0 2455689.05998 ± 0.00259, P 3.2542718 ± 0.0000198 d, 141 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.819 +0.192 −0.312 g/cm³, every a/R★ from it): Rp/R★ 0.01195 +0.00047 −0.00038, i 87.50 +1.73 −2.79°, b 0.339 +0.268 −0.228, a/R★ 7.71 +0.56 −1.14.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 3893 m/s, mass < 29.27 M Jup (95%), e held.

![Kepler-140 b folded, Kepler](figures/Kepler-140_b_kepler_fold.svg)

## Kepler-140 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.34) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 13 | 26.8 | 0.01355 +0.00060 −0.00054 | 89.55 +0.27 −0.27 | 0.547 +0.172 −0.302 | 69.88 +9.48 −12.20 | 8.583 +0.278 −0.324 | 184 +17 −14 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.34; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.8 yr; T0 2455753.421583 ± 0.005120, P 91.35004490 ± 1.1e-3 d; χ²ᵣ 0.7365, scatter 28.78 min (median error 26.8 min). No flag.

No period stands out in the O − C.

Period change (not significant): -175100 ± 164000 ms/yr (ΔBIC 1.427).

![O − C of Kepler-140 c](figures/Kepler-140_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.819 +0.192 −0.312 g/cm³, every a/R★ from it): Rp/R★ 0.01343 +0.00060 −0.00044, i 89.60 +0.14 −0.24°, b 0.502 +0.180 −0.152, a/R★ 71.23 +5.16 −10.50.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 7096 m/s, mass < 178.9 M Jup (95%), e held.

![Kepler-140 c folded, Kepler](figures/Kepler-140_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-140 b, Kepler-140 c subtracted; 84,963 points over 1875.84 d, white noise 3114 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.12926 d | 24560 | 1.68 | 22.62 | 1 | unstable (1 transit with data; odd/even depths differ by 12.8σ (19177 and 60007 ppm): an eclipsing binary at 176.2585 d?) |
| 91.68559 d | 9546 | 1.97 | 15.24 | 3 | residue (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 65.5) |
| 85.49816 d | 11200 | 1.8 | 14.38 | 2 | unstable (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 12, -6.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 9.3σ (18251 and 3875 ppm): an eclipsing binary at 170.9963 d?) |
| 96.58552 d | 8681 | 1.82 | 13.63 | 3 | unstable (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 3, 8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.6σ (11242 and 2442 ppm): an eclipsing binary at 193.1710 d?) |
| 95.41668 d | 3516 | 4.56 | 12.47 | 5 | unstable (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 48.7) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-140 b, Kepler-140 c subtracted; 227,480 points over 1470.42 d, white noise 104 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.997056 d | 26.07 | 1.28 | 6.103 | 196 | alias |
| 12.36838 d | 35.51 | 2.1 | 6.004 | 104 | alias |
| 66.62125 d | 62.17 | 3.99 | 5.986 | 18 | candidate (one transit deviates (epoch 15, 4.3σ; another planet's transit or a gap's edge?)) |
| 6.236943 d | 17.29 | 4.25 | 5.818 | 201 | candidate |
| 2.184165 d | 17.27 | 1.28 | 5.458 | 355 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-140 b, Kepler-140 c subtracted; 312,524 points over 5605.67 d, white noise 107.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.04322 d | 72.43 | 2.84 | 5.945 | 23 | candidate |
| 68.25149 d | 80.29 | 2 | 5.509 | 23 | alias |
| 48.44694 d | 40.53 | 4.57 | 5.124 | 29 | alias |
| 63.43276 d | 48.91 | 2.71 | 4.375 | 25 | alias |
| 80.06427 d | 57.86 | 2.7 | 4.078 | 17 | alias (one transit deviates (epoch 55, 5.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

