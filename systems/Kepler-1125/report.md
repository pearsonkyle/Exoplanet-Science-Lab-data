# Kepler-1125

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184009076 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr005546761 | 20 | 29 min, 59 s | 440,238 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 30.33 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 3.55 mmag (an upper bound).

## Kepler-1125 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 15.2) | — | 0.01521 +0.00052 −0.00051 | 89.62 +0.27 −0.38 | 0.161 +0.155 −0.115 | 24.04 +1.02 −0.96 | 5.584 +0.197 −0.216 | 231 +16 −15 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 68 transits folded at one period: T0 2455689.06942 ± 0.00501, P 17.6699162 ± 0.00021 d, 216 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1125 b folded, Kepler](figures/Kepler-1125_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1125 b subtracted; 36,402 points over 52.6538 d, white noise 32390 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7069622 d | 4590 | 1.7 | 6.377 | 71 | alias |
| 0.5298643 d | 4324 | 1.21 | 6.016 | 96 | candidate |
| 3.71869 d | 6532 | 2.92 | 5.413 | 14 | candidate |
| 16.73522 d | 15810 | 2.22 | 5.187 | 3 | unstable (single event: one transit carries 60% of the SNR²) |
| 1.060817 d | 5400 | 1.14 | 5.163 | 48 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1125 b subtracted; 438,943 points over 1459.46 d, white noise 359.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.827342 d | 145.1 | 0.794 | 5.707 | 35 | candidate |
| 6.766766 d | 137.6 | 0.759 | 5.646 | 38 | candidate |
| 4.201293 d | 126.4 | 0.533 | 5.618 | 67 | candidate |
| 4.056749 d | 74.81 | 1.51 | 5.606 | 235 | alias |
| 0.540792 d | 63.69 | 0.252 | 5.388 | 512 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1125 b subtracted; 475,345 points over 5594.7 d, white noise 363 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.056758 d | 75.3 | 1.51 | 5.647 | 247 | alias |
| 65.80435 d | 275.6 | 1.47 | 5.452 | 16 | candidate |
| 2.710383 d | 74.64 | 0.715 | 4.741 | 120 | alias |
| 4.504037 d | 86.47 | 0.847 | 4.689 | 74 | alias |
| 0.8841318 d | 60.06 | 0.293 | 4.282 | 373 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

