# Kepler-178

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158394235 | 4 | 2 min | 64,134 | 2460313 to 2460559 |
| Kepler | kplr009941859 | 21 | 29 min, 59 s | 461,150 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 16.88 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-178 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 66) | — | 0.02489 +0.00034 −0.00037 | 88.86 +0.31 −0.26 | 0.412 +0.074 −0.101 | 20.70 +0.91 −0.82 | 3.315 +0.035 −0.026 | 619 +17 −18 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455689.62688 ± 0.00286, P 9.5766704 ± 0.000065 d, 636 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.873 +0.180 −0.203 g/cm³, every a/R★ from it): Rp/R★ 0.02369 +0.00055 −0.00057, i 89.16 +0.41 −0.32°, b 0.307 +0.105 −0.143, a/R★ 20.86 +0.65 −0.78.

**Velocities:** no velocities.

![Kepler-178 b folded, Kepler](figures/Kepler-178_b_kepler_fold.svg)

## Kepler-178 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.41) | — | — | — | — | — | — | — | not run |
| Kepler | 53 | folded (SNR 36.3) | — | 0.02856 +0.00080 −0.00076 | 88.51 +0.08 −0.07 | 0.887 +0.010 −0.013 | 34.12 +1.37 −1.27 | 2.397 +0.058 −0.054 | 816 +46 −43 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455697.37597 ± 0.00191, P 20.5527414 ± 0.0000934 d, 637 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.873 +0.180 −0.203 g/cm³, every a/R★ from it): Rp/R★ 0.02899 +0.00069 −0.00062, i 88.55 +0.06 −0.07°, b 0.879 +0.010 −0.010, a/R★ 34.71 +1.08 −1.30.

**Velocities:** no velocities.

![Kepler-178 c folded, Kepler](figures/Kepler-178_c_kepler_fold.svg)

## Kepler-178 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.65) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 13 | 8.87 | 0.02966 +0.00059 −0.00062 | 89.59 +0.04 −0.03 | 0.684 +0.032 −0.037 | 96.56 +3.95 −3.68 | 5.884 +0.095 −0.089 | 880 +36 −36 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.65; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 4.0 yr; T0 2455746.609925 ± 0.004010, P 96.67812526 ± 7.7e-4 d; χ²ᵣ 6.003, scatter 19.99 min (median error 8.87 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -170200 ± 135000 ms/yr (ΔBIC -6.969).

![O − C of Kepler-178 d](figures/Kepler-178_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.873 +0.180 −0.203 g/cm³, every a/R★ from it): Rp/R★ 0.02964 +0.00049 −0.00049, i 89.60 +0.03 −0.03°, b 0.679 +0.031 −0.028, a/R★ 97.45 +3.03 −3.66.

**Velocities:** no velocities.

![Kepler-178 d folded, Kepler](figures/Kepler-178_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-178 b, Kepler-178 c, Kepler-178 d subtracted; 63,762 points over 246.343 d, white noise 15380 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.27493 d | 7672 | 5.19 | 7.06 | 2 | untested (single event: one transit carries 56% of the SNR²) |
| 13.56609 d | 4716 | 3.83 | 6.553 | 6 | alias |
| 53.26627 d | 6331 | 2.65 | 5.824 | 3 | alias |
| 1.498713 d | 3028 | 0.548 | 5.564 | 59 | candidate |
| 1.851714 d | 3737 | 0.44 | 5.529 | 48 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-178 b, Kepler-178 c, Kepler-178 d subtracted; 459,837 points over 1459.46 d, white noise 251 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.854301 d | 80.56 | 0.72 | 6.158 | 77 | alias |
| 6.655996 d | 78.52 | 1.28 | 6.086 | 123 | alias |
| 1.656964 d | 80.35 | 0.282 | 5.795 | 178 | alias |
| 11.56288 d | 104.4 | 1.15 | 5.785 | 49 | alias |
| 1.86498 d | 54.46 | 0.63 | 5.588 | 155 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-178 b, Kepler-178 c, Kepler-178 d subtracted; 523,761 points over 5594.69 d, white noise 253.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.55492 d | 92.53 | 1.44 | 5.259 | 83 | alias |
| 54.88041 d | 102.2 | 4.58 | 5.161 | 23 | alias |
| 26.69311 d | 119.1 | 1.53 | 4.897 | 44 | alias |
| 50.24857 d | 117.3 | 2.73 | 4.861 | 25 | candidate |
| 27.37684 d | 93.31 | 2.23 | 4.682 | 45 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

