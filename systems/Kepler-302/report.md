# Kepler-302

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007898352 | 22 | 29 min, 59 s | 422,765 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no light curve. ZTF g: 18.07 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-302 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 39 | folded (SNR 29.4) | — | 0.02798 +0.00057 −0.00057 | 89.44 +0.27 −0.21 | 0.379 +0.112 −0.173 | 38.38 +2.04 −2.11 | 5.741 +0.073 −0.070 | 783 +32 −32 | ok, 39 windows |

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455704.05505 ± 0.00503, P 30.1836051 ± 0.00036 d, 752 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.042 +0.073 −0.057 g/cm³, every a/R★ from it): Rp/R★ 0.02807 +0.00053 −0.00060, i 89.30 +0.10 −0.08°, b 0.453 +0.041 −0.056, a/R★ 36.89 +0.84 −0.69.

**Velocities:** no velocities.

![Kepler-302 b folded, Kepler](figures/Kepler-302_b_kepler_fold.svg)

## Kepler-302 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 10 | 2.52 | 0.09376 +0.00086 −0.00088 | 89.50 +0.02 −0.02 | 0.834 +0.011 −0.014 | 96.42 +2.61 −2.22 | 7.142 +0.074 −0.072 | 8792 +162 −164 | ok, 10 windows |

**All missions on one line:** 10 times over 3.8 yr; T0 2455760.585051 ± 0.000754, P 127.28236239 ± 2.1e-4 d; χ²ᵣ 1.769, scatter 3.312 min (median error 2.52 min). No flag.

No period stands out in the O − C.

Period change (not significant): 59230 ± 34500 ms/yr (ΔBIC -2.904).

![O − C of Kepler-302 c](figures/Kepler-302_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.042 +0.073 −0.057 g/cm³, every a/R★ from it): Rp/R★ 0.09343 +0.00082 −0.00072, i 89.50 +0.02 −0.01°, b 0.837 +0.009 −0.012, a/R★ 96.29 +2.20 −1.80.

**Velocities:** no velocities.

![Kepler-302 c folded, Kepler](figures/Kepler-302_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-302 b, Kepler-302 c subtracted; 421,708 points over 1459.45 d, white noise 494.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.28391 d | 466.9 | 1.95 | 6.89 | 17 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 13, 16.2σ; another planet's transit or a gap's edge?)) |
| 68.00705 d | 244.5 | 6 | 6.747 | 18 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 14, 6.9σ; another planet's transit or a gap's edge?)) |
| 83.3005 d | 425.7 | 2.37 | 6.743 | 15 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 12, 15.7σ; another planet's transit or a gap's edge?)) |
| 56.79457 d | 505 | 1.22 | 6.399 | 11 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 20.0) |
| 51.45472 d | 272.6 | 2.73 | 5.896 | 25 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, 15.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

