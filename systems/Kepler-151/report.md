# Kepler-151

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137410997 | 4 | 2 min | 73,057 | 2460313 to 2460559 |
| Kepler | kplr005791986 | 20 | 29 min, 59 s | 274,626 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 21.29 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 2.017 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-151 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | 76 | 7.26 | 0.03446 +0.00054 −0.00061 | 88.56 +0.10 −0.10 | 0.763 +0.023 −0.027 | 30.34 +1.22 −1.14 | 2.680 +0.044 −0.044 | 1187 +37 −42 | ok, 76 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 76 times over 3.9 yr; T0 2455694.863263 ± 0.000582, P 15.22893516 ± 2.3e-5 d; χ²ᵣ 1.133, scatter 7.969 min (median error 7.26 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1053 ± 3670 ms/yr (ΔBIC 4.238).

![O − C of Kepler-151 b](figures/Kepler-151_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.281 +0.287 −0.254 g/cm³, every a/R★ from it): Rp/R★ 0.03477 +0.00065 −0.00067, i 88.57 +0.10 −0.10°, b 0.759 +0.024 −0.028, a/R★ 30.36 +1.22 −1.17.

**Velocities:** no velocities.

![Kepler-151 b folded, Kepler](figures/Kepler-151_b_kepler_fold.svg)

## Kepler-151 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 29.3) | — | 0.02491 +0.00051 −0.00057 | 89.00 +0.08 −0.08 | 0.733 +0.030 −0.032 | 41.83 +1.71 −1.60 | 3.228 +0.073 −0.080 | 620 +26 −28 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 56 transits folded at one period: T0 2455695.33425 ± 0.00268, P 24.6745721 ± 0.000157 d, 533 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.281 +0.287 −0.254 g/cm³, every a/R★ from it): Rp/R★ 0.02481 +0.00060 −0.00059, i 89.01 +0.08 −0.07°, b 0.720 +0.029 −0.032, a/R★ 41.87 +1.69 −1.62.

**Velocities:** no velocities.

![Kepler-151 c folded, Kepler](figures/Kepler-151_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-151 b, Kepler-151 c subtracted; 72,684 points over 246.34 d, white noise 21420 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.475759 d | 11010 | 0.475 | 6.3 | 14 | candidate |
| 13.32255 d | 9235 | 1.36 | 6.257 | 7 | candidate |
| 12.05615 d | 10720 | 0.754 | 6.123 | 9 | candidate (single event: one transit carries 60% of the SNR²) |
| 9.041101 d | 7754 | 0.998 | 5.65 | 11 | candidate |
| 13.52689 d | 5581 | 2.72 | 5.312 | 7 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-151 b, Kepler-151 c subtracted; 273,839 points over 1459.45 d, white noise 282.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.30937 d | 150.2 | 1.67 | 6.516 | 59 | candidate |
| 33.92975 d | 142.4 | 3.02 | 6.466 | 35 | alias |
| 1.272987 d | 38.71 | 1.47 | 6.393 | 943 | alias (inconsistent depths: χ²/dof 1.3) |
| 0.7453551 d | 47.3 | 0.522 | 6.072 | 202 | alias (inconsistent depths: χ²/dof 1.9) |
| 7.816015 d | 76.7 | 2.03 | 5.976 | 161 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-151 b, Kepler-151 c subtracted; 346,627 points over 5594.69 d, white noise 285.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.2843 d | 312.7 | 1.52 | 6.803 | 16 | alias (one transit deviates (epoch 13, 4.7σ; another planet's transit or a gap's edge?)) |
| 19.3094 d | 151.1 | 1.67 | 6.538 | 65 | alias |
| 13.70337 d | 155.4 | 0.944 | 6.36 | 20 | alias |
| 33.92976 d | 141.1 | 3.02 | 6.318 | 38 | alias |
| 39.8197 d | 191.7 | 1.8 | 6.055 | 31 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

