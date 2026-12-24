# Kepler-136

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272375343 | 8 | 30 min, 2 min | 113,636 | 2458683 to 2460559 |
| Kepler | kplr007050989 | 21 | 29 min, 59 s | 443,960 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 2.416 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-136 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 90 | 80 | 9.23 | 0.01715 +0.00032 −0.00031 | 86.73 +0.15 −0.14 | 0.876 +0.009 −0.011 | 15.35 +0.54 −0.49 | 2.983 +0.047 −0.039 | 294 +11 −10 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 80 times over 4.0 yr; T0 2455738.058038 ± 0.001070, P 11.57885011 ± 2.7e-5 d; χ²ᵣ 2.995, scatter 18.88 min (median error 9.23 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3934 ± 4320 ms/yr (ΔBIC 1.903).

![O − C of Kepler-136 b](figures/Kepler-136_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.515 +0.056 −0.050 g/cm³, every a/R★ from it): Rp/R★ 0.01724 +0.00044 −0.00044, i 86.72 +0.14 −0.15°, b 0.880 +0.009 −0.011, a/R★ 15.39 +0.54 −0.52.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 1525 m/s, mass < 19.27 M Jup (95%), e held.

![Kepler-136 b folded, Kepler](figures/Kepler-136_b_kepler_fold.svg)

## Kepler-136 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered | — | — | — | — | — | — | — | not run |
| Kepler | 61 | 59 | 11.2 | 0.01573 +0.00029 −0.00027 | 87.47 +0.13 −0.12 | 0.853 +0.012 −0.013 | 19.31 +0.71 −0.64 | 3.583 +0.047 −0.045 | 247 +9 −8 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either.

**All missions on one line:** 59 times over 4.0 yr; T0 2455653.737436 ± 0.001170, P 16.39924181 ± 4.4e-5 d; χ²ᵣ 1.859, scatter 17.32 min (median error 11.2 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3008 ± 6810 ms/yr (ΔBIC 3.715).

![O − C of Kepler-136 c](figures/Kepler-136_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.515 +0.056 −0.050 g/cm³, every a/R★ from it): Rp/R★ 0.01578 +0.00041 −0.00041, i 87.47 +0.12 −0.12°, b 0.856 +0.013 −0.014, a/R★ 19.41 +0.68 −0.65.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 1334 m/s, mass < 18.98 M Jup (95%), e held.

![Kepler-136 c folded, Kepler](figures/Kepler-136_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-136 b, Kepler-136 c subtracted; 113,200 points over 1875.82 d, white noise 2311 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6951455 d | 247.5 | 3.03 | 12.07 | 291 | threshold (secondary eclipse at phase 0.332, 92% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |
| 0.9268754 d | 265.3 | 3.04 | 11.39 | 221 | threshold (secondary eclipse at phase 0.752, 94% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 1.15858 d | 274.8 | 3.02 | 10.43 | 175 | threshold (secondary eclipse at phase 0.815, 85% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 0.5130041 d | 271.5 | 1.39 | 9.997 | 372 | threshold (secondary eclipse at phase 0.358, 91% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 1.85373 d | 336 | 2.63 | 9.096 | 110 | threshold (secondary eclipse at phase 0.385, 92% of the transit's depth (SNR 8.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-136 b, Kepler-136 c subtracted; 442,232 points over 1470.43 d, white noise 73.15 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.8. Listed: 0.5130188 d (51.27 ppm, SNR 41.93, 2049 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5130188 d | 51.27 | 1.77 | 41.93 | 2049 | threshold (secondary eclipse at phase 0.311, 89% of the transit's depth (SNR 37.5): a companion that bright is a star (eclipsing binary)) |
| 0.6840243 d | 56.74 | 1.63 | 38.51 | 1524 | threshold (secondary eclipse at phase 0.745, 89% of the transit's depth (SNR 34.1): a companion that bright is a star (eclipsing binary)) |
| 0.8550281 d | 52.85 | 1.76 | 33.4 | 1225 | threshold (secondary eclipse at phase 0.415, 87% of the transit's depth (SNR 29.2): a companion that bright is a star (eclipsing binary)) |
| 1.026034 d | 54.21 | 1.71 | 30.86 | 1019 | alias (secondary eclipse at phase 0.337, 99% of the transit's depth (SNR 30.6): a companion that bright is a star (eclipsing binary)) |
| 1.197037 d | 51.94 | 1.8 | 27.95 | 874 | threshold (odd/even depths differ by 3.6σ; odd/even depths differ by 3.4σ (46 and 58 ppm): an eclipsing binary at 2.3941 d?; secondary eclipse at phase 0.573, 99% of the transit's depth (SNR 27.8): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-136 b, Kepler-136 c subtracted; 555,442 points over 5605.67 d, white noise 77.63 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Listed: 0.5130158 d (51.53 ppm, SNR 44.45, 2449 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5130158 d | 51.53 | 1.79 | 44.45 | 2449 | threshold (secondary eclipse at phase 0.655, 96% of the transit's depth (SNR 42.6): a companion that bright is a star (eclipsing binary)) |
| 0.6840232 d | 56.89 | 1.63 | 40.64 | 1817 | threshold (secondary eclipse at phase 0.513, 89% of the transit's depth (SNR 36.3): a companion that bright is a star (eclipsing binary)) |
| 0.8550277 d | 52.97 | 1.76 | 35.09 | 1460 | threshold (one transit deviates (epoch 51, 3.4σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.415, 88% of the transit's depth (SNR 30.9): a companion that bright is a star (eclipsing binary)) |
| 1.026034 d | 54.27 | 1.71 | 32.44 | 1216 | threshold (secondary eclipse at phase 0.337, 99% of the transit's depth (SNR 32.2): a companion that bright is a star (eclipsing binary)) |
| 1.197035 d | 52.1 | 1.8 | 29.38 | 1042 | threshold (odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (46 and 58 ppm): an eclipsing binary at 2.3941 d?; secondary eclipse at phase 0.573, 99% of the transit's depth (SNR 29.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

