# Kepler-156

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122374620 | 2 | 2 min | 34,848 | 2460313 to 2460533 |
| Kepler | kplr002438264 | 20 | 29 min, 59 s | 274,622 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 17.65 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-156 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 249 | folded (SNR 59.8) | — | 0.02772 +0.00044 −0.00041 | 86.79 +0.18 −0.17 | 0.812 +0.016 −0.020 | 14.52 +0.52 −0.51 | 1.653 +0.031 −0.030 | 769 +24 −23 | ok, 247 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 276 transits folded at one period: T0 2455695.19530 ± 0.00134, P 4.9734445 ± 0.0000158 d, 655 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.310 +0.155 −0.173 g/cm³, every a/R★ from it): Rp/R★ 0.02842 +0.00054 −0.00051, i 86.79 +0.11 −0.12°, b 0.810 +0.014 −0.013, a/R★ 14.46 +0.32 −0.37.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 30090 m/s, mass < 274.6 M Jup (95%), e held.

![Kepler-156 b folded, Kepler](figures/Kepler-156_b_kepler_fold.svg)

## Kepler-156 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | 74 | 8.77 | 0.02802 +0.00040 −0.00042 | 89.71 +0.19 −0.22 | 0.161 +0.116 −0.102 | 31.30 +0.60 −0.77 | 3.923 +0.058 −0.044 | 785 +23 −23 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 74 times over 3.9 yr; T0 2455647.206442 ± 0.000760, P 15.90686777 ± 3.0e-5 d; χ²ᵣ 1.358, scatter 12.56 min (median error 8.77 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4271 ± 4680 ms/yr (ΔBIC 3.173).

![O − C of Kepler-156 c](figures/Kepler-156_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.310 +0.155 −0.173 g/cm³, every a/R★ from it): Rp/R★ 0.02817 +0.00047 −0.00049, i 89.68 +0.22 −0.24°, b 0.177 +0.126 −0.119, a/R★ 31.38 +0.69 −0.80.

**Transits and velocities in one fit** (13 velocities: Gaia RVS, 13): the sets are too coarse for this planet: K < 20300 m/s, mass < 269.3 M Jup (95%), e held.

![Kepler-156 c folded, Kepler](figures/Kepler-156_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-156 b, Kepler-156 c subtracted; 34,635 points over 220.276 d, white noise 17570 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.027077 d | 2835 | 1.04 | 5.512 | 49 | candidate |
| 3.724419 d | 5434 | 0.938 | 5.468 | 14 | alias |
| 0.9613145 d | 6917 | 0.162 | 5.453 | 50 | candidate |
| 7.448562 d | 8396 | 0.851 | 5.269 | 6 | alias |
| 0.750897 d | 3714 | 0.387 | 5.159 | 65 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-156 b, Kepler-156 c subtracted; 273,847 points over 1459.45 d, white noise 243.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.65009 d | 302.7 | 3.15 | 9.903 | 14 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 7, 18.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.8σ (537 and 116 ppm): an eclipsing binary at 169.3002 d?) |
| 91.10308 d | 278.6 | 4.08 | 9.877 | 13 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 6, 19.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.7σ (114 and 493 ppm): an eclipsing binary at 182.2062 d?) |
| 63.25711 d | 206.3 | 3.48 | 8.542 | 20 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 9, 19.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 5.9σ (348 and 63 ppm): an eclipsing binary at 126.5142 d?) |
| 36.717 d | 198.7 | 2.14 | 8.276 | 34 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 17, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (333 and 93 ppm): an eclipsing binary at 73.4340 d?) |
| 28.91177 d | 123.1 | 3.42 | 7.418 | 44 | threshold (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 21, 20.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-156 b, Kepler-156 c subtracted; 308,588 points over 5568.63 d, white noise 253.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.64863 d | 306.8 | 3.15 | 10.17 | 15 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 7, 18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.1σ (554 and 119 ppm): an eclipsing binary at 169.2973 d?) |
| 91.1026 d | 278.4 | 4.08 | 10.02 | 15 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 6, 19.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (114 and 493 ppm): an eclipsing binary at 182.2052 d?) |
| 73.43625 d | 253.5 | 3.8 | 9.735 | 17 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 8, 19.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 7.3σ (71 and 452 ppm): an eclipsing binary at 146.8725 d?) |
| 86.33874 d | 238.3 | 4.01 | 9.419 | 16 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 7, 20.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (399 and 128 ppm): an eclipsing binary at 172.6775 d?) |
| 63.25974 d | 183.7 | 4.45 | 8.75 | 21 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 9, 20.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (305 and 56 ppm): an eclipsing binary at 126.5195 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

