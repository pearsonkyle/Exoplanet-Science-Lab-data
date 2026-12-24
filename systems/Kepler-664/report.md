# Kepler-664

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299033092 | 3 | 2 min | 46,106 | 2460480 to 2460559 |
| Kepler | kplr010854555 | 19 | 29 min, 59 s | 272,997 | 2455003 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 30.99 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-664 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 484 | folded (SNR 37.1) | — | 0.02425 +0.00058 −0.00053 | 85.37 +0.58 −0.56 | 0.703 +0.042 −0.055 | 8.70 +0.55 −0.49 | 1.655 +0.052 −0.041 | 588 +29 −25 | ok, 481 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 525 transits folded at one period: T0 2455714.28632 ± 0.00141, P 2.5255938 ± 0.0000087 d, 530 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-664 b folded, Kepler](figures/Kepler-664_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-664 b subtracted; 45,839 points over 79.3181 d, white noise 32140 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.87978 d | 10450 | 5.29 | 6.125 | 3 | candidate |
| 14.43458 d | 8666 | 5.76 | 6.05 | 4 | candidate |
| 22.43419 d | 12720 | 3.07 | 5.686 | 3 | alias (single event: one transit carries 66% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (4391 and 18441 ppm): an eclipsing binary at 44.8684 d?) |
| 0.9683382 d | 9499 | 0.245 | 5.575 | 66 | candidate |
| 0.6083185 d | 6994 | 0.26 | 5.371 | 106 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-664 b subtracted; 272,258 points over 1421.2 d, white noise 482.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.18501 d | 318.3 | 4.1 | 6.721 | 16 | candidate |
| 0.619625 d | 73.66 | 0.433 | 5.564 | 245 | alias (inconsistent depths: χ²/dof 1.7) |
| 2.311534 d | 117.6 | 0.612 | 5.473 | 64 | unstable (inconsistent depths: χ²/dof 1.9) |
| 0.5798638 d | 102.2 | 0.191 | 5.301 | 257 | alias |
| 1.681107 d | 74.75 | 1.02 | 5.251 | 147 | alias (one transit deviates (epoch 366, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-664 b subtracted; 318,184 points over 5556.44 d, white noise 490.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.18462 d | 320 | 4.04 | 6.768 | 17 | candidate |
| 32.04524 d | 206 | 3.6 | 5.977 | 40 | candidate |
| 54.88925 d | 227.2 | 3.98 | 5.466 | 24 | candidate (one transit deviates (epoch 16, 5.9σ; another planet's transit or a gap's edge?)) |
| 28.85396 d | 202.9 | 2.61 | 5.35 | 45 | alias |
| 8.593074 d | 71.5 | 5.48 | 5.338 | 154 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

