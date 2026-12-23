# Kepler-120

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121458707 | 4 | 2 min | 70,025 | 2460313 to 2460533 |
| Kepler | kplr004249725 | 24 | 29 min, 59 s | 535,425 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 15.1 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-120 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.57) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | 176 | 6.7 | 0.03222 +0.00048 −0.00041 | 89.17 +0.49 −0.37 | 0.254 +0.104 −0.146 | 17.60 +0.46 −0.56 | 2.741 +0.023 −0.023 | 1038 +31 −26 | ok, 176 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.57; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 176 times over 4.0 yr; T0 2455685.280319 ± 0.000373, P 6.31250930 ± 6.2e-6 d; χ²ᵣ 1.339, scatter 8.416 min (median error 6.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -209.9 ± 946 ms/yr (ΔBIC 5.105).

![O − C of Kepler-120 b](figures/Kepler-120_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.664 +0.208 −0.258 g/cm³, every a/R★ from it): Rp/R★ 0.03186 +0.00068 −0.00063, i 89.20 +0.49 −0.41°, b 0.250 +0.116 −0.148, a/R★ 17.77 +0.45 −0.59.

**Velocities:** no velocities.

![Kepler-120 b folded, Kepler](figures/Kepler-120_b_kepler_fold.svg)

## Kepler-120 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 87 | folded (SNR 43.6) | — | 0.02502 +0.00047 −0.00054 | 89.24 +0.27 −0.19 | 0.375 +0.081 −0.120 | 28.20 +1.06 −0.97 | 3.303 +0.055 −0.047 | 626 +24 −27 | ok, 87 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 100 transits folded at one period: T0 2455693.05671 ± 0.00285, P 12.7945723 ± 0.0000864 d, 623 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.664 +0.208 −0.258 g/cm³, every a/R★ from it): Rp/R★ 0.02460 +0.00061 −0.00060, i 89.24 +0.18 −0.19°, b 0.376 +0.080 −0.090, a/R★ 28.46 +0.72 −0.95.

**Velocities:** no velocities.

![Kepler-120 c folded, Kepler](figures/Kepler-120_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-120 b, Kepler-120 c subtracted; 69,623 points over 220.276 d, white noise 15670 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.30587 d | 14450 | 0.994 | 5.873 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 4.895962 d | 7333 | 0.343 | 5.689 | 20 | candidate |
| 15.75671 d | 10960 | 0.761 | 5.561 | 4 | candidate (single event: one transit carries 55% of the SNR²) |
| 14.50608 d | 11220 | 0.477 | 5.478 | 6 | candidate |
| 1.002816 d | 1624 | 1.22 | 5.216 | 95 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-120 b, Kepler-120 c subtracted; 533,841 points over 1459.46 d, white noise 314.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.555635 d | 73.7 | 0.583 | 6.371 | 219 | candidate |
| 5.85546 d | 139.3 | 0.547 | 6.008 | 58 | alias |
| 1.256491 d | 98.52 | 0.233 | 5.954 | 269 | alias |
| 2.677877 d | 63.83 | 1.13 | 5.807 | 209 | candidate |
| 3.75026 d | 104.4 | 0.579 | 5.77 | 91 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-120 b, Kepler-120 c subtracted; 603,464 points over 5568.63 d, white noise 315.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.48553 d | 160.4 | 1.52 | 6.275 | 60 | candidate |
| 88.0591 d | 332.2 | 1.47 | 6.036 | 14 | alias |
| 43.82288 d | 183.4 | 1.69 | 5.271 | 29 | candidate |
| 15.77087 d | 143.1 | 1.02 | 5.188 | 32 | alias |
| 37.45071 d | 195.2 | 1.28 | 5.175 | 27 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

