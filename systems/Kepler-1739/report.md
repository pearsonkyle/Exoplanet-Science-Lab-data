# Kepler-1739

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272279981 | 3 | 2 min | 55,097 | 2459420 to 2459824 |
| Kepler | kplr010482160 | 17 | 29 min, 59 s | 313,226 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 17.82 ppt. ZTF g: 4.141 d in 1 of 2 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 3 seasons, rms beyond its errors 3.803 mmag (an upper bound).

## Kepler-1739 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | part by part | — | 0.09035 +0.00414 −0.00872 | 87.08 +0.21 −0.22 | 0.899 +0.025 −0.034 | 17.59 +0.85 −0.91 | 1.939 +0.165 −0.133 | 8163 +765 −1500 | ok, 11 windows |
| Kepler | 135 | folded (SNR 30.1) | — | 0.02708 +0.00136 −0.00112 | 86.91 +0.16 −0.16 | 0.942 +0.006 −0.007 | 17.47 +0.82 −0.80 | 1.312 +0.047 −0.037 | 734 +75 −60 | ok, 134 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459435.01636 ± null, P 7.2386101 ± 0.0295 d, 2660 ppm in the fold.

Kepler: too shallow to time transit by transit; all 150 transits folded at one period: T0 2455697.32861 ± 0.000994, P 7.3437336 ± 0.0000173 d, 509 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1739 b folded, TESS](figures/Kepler-1739_b_tess_fold.svg)

![Kepler-1739 b folded, Kepler](figures/Kepler-1739_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1739 b subtracted; 54,501 points over 403.615 d, white noise 20320 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.200182 d | 7368 | 0.419 | 5.768 | 23 | candidate |
| 0.6623397 d | 4583 | 0.203 | 5.56 | 115 | candidate |
| 0.8815712 d | 7707 | 0.0928 | 5.469 | 66 | candidate |
| 3.904108 d | 6453 | 0.571 | 5.334 | 19 | candidate |
| 1.422231 d | 3299 | 0.74 | 5.15 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1739 b subtracted; 312,470 points over 1459.45 d, white noise 274.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.24655 d | 239.4 | 2.41 | 5.59 | 10 | alias |
| 1.919592 d | 75.28 | 0.452 | 5.533 | 99 | alias |
| 10.15855 d | 93.82 | 1.47 | 5.394 | 97 | alias |
| 2.873375 d | 67.68 | 0.786 | 5.325 | 67 | alias |
| 4.16542 d | 69.51 | 0.779 | 4.569 | 45 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1739 b subtracted; 365,726 points over 4857.53 d, white noise 277.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.795475 d | 103.9 | 0.634 | 4.782 | 41 | unstable |
| 9.698479 d | 124.6 | 0.607 | 4.682 | 27 | alias |
| 6.053091 d | 77.03 | 0.882 | 4.382 | 42 | candidate (one transit deviates (epoch 802, -4.1σ; another planet's transit or a gap's edge?)) |
| 2.976507 d | 67.82 | 0.524 | 4.307 | 89 | alias |
| 5.430915 d | 69.4 | 0.924 | 4.196 | 48 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

