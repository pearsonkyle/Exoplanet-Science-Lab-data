# Kepler-1032

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122139228 | 1 | 2 min | 17,277 | 2460480 to 2460506 |
| Kepler | kplr004917596 | 20 | 29 min, 59 s | 309,860 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 73.33 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 6.266 mmag (an upper bound). ZTF r: 24.78 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-1032 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 385 | folded (SNR 31.9) | — | 0.02497 +0.00070 −0.00071 | 86.64 +0.27 −0.25 | 0.706 +0.039 −0.041 | 12.05 +0.37 −0.38 | 1.558 +0.058 −0.067 | 624 +36 −35 | ok, 384 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 414 transits folded at one period: T0 2455693.27092 ± 0.00134, P 3.2901041 ± 0.0000105 d, 516 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1032 b folded, Kepler](figures/Kepler-1032_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1032 b subtracted; 17,177 points over 26.4088 d, white noise 73680 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.85095 d | 61780 | 0.612 | 5.464 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.832089 d | 60710 | 0.166 | 5.359 | 11 | candidate |
| 12.02272 d | 46700 | 0.95 | 5.155 | 3 | candidate |
| 0.7374434 d | 30600 | 0.19 | 4.957 | 32 | candidate |
| 2.405247 d | 25740 | 0.812 | 4.813 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1032 b subtracted; 309,058 points over 1459.45 d, white noise 506.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.08678 d | 170.4 | 2.4 | 6.644 | 98 | alias (one transit deviates (epoch 68, 3.9σ; another planet's transit or a gap's edge?)) |
| 92.86922 d | 513 | 1.88 | 6.443 | 13 | candidate |
| 2.22387 d | 161.1 | 0.354 | 5.787 | 79 | alias |
| 1.463038 d | 88.46 | 0.739 | 5.634 | 120 | candidate |
| 2.185719 d | 152.8 | 0.334 | 5.357 | 82 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1032 b subtracted; 326,235 points over 5541.79 d, white noise 506.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.08675 d | 178.4 | 2.21 | 6.67 | 100 | alias (one transit deviates (epoch 68, 3.7σ; another planet's transit or a gap's edge?)) |
| 92.86923 d | 513.2 | 1.88 | 6.494 | 14 | alias |
| 10.66915 d | 369.5 | 0.385 | 6.354 | 19 | alias |
| 9.473815 d | 134.3 | 2.15 | 5.755 | 134 | candidate |
| 1.463038 d | 88.86 | 0.739 | 5.683 | 136 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

