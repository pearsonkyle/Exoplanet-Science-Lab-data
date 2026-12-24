# Kepler-501

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169176340 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr006383785 | 17 | 29 min, 59 s | 256,735 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 22.07 ppt. ZTF g: 18.05 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: 15.91 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-501 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.84) | — | — | — | — | — | — | — | not run |
| Kepler | 202 | 194 | 6.33 | 0.03592 +0.00097 −0.00109 | 87.70 +1.24 −0.84 | 0.536 +0.118 −0.256 | 13.31 +1.79 −1.36 | 2.869 +0.042 −0.033 | 1290 +71 −77 | ok, 194 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.84; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 22 windows (the model integrates over the longer exposure).

**All missions on one line:** 194 times over 4.0 yr; T0 2455699.203390 ± 0.000302, P 5.64068237 ± 4.3e-6 d; χ²ᵣ 1.042, scatter 6.706 min (median error 6.33 min). No flag.

No period stands out in the O − C.

Period change (not significant): 263.6 ± 716 ms/yr (ΔBIC 5.127).

![O − C of Kepler-501 b](figures/Kepler-501_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.234 +0.329 −0.298 g/cm³, every a/R★ from it): Rp/R★ 0.03641 +0.00089 −0.00082, i 87.35 +0.65 −0.68°, b 0.590 +0.085 −0.111, a/R★ 12.76 +1.05 −1.12.

**Velocities:** no velocities.

![Kepler-501 b folded, Kepler](figures/Kepler-501_b_kepler_fold.svg)

## Kepler-501 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.69) | — | — | — | — | — | — | — | not run |
| Kepler | 303 | folded (SNR 17.4) | — | 0.01204 +0.00046 −0.00048 | 87.84 +1.47 −1.44 | 0.364 +0.190 −0.240 | 9.63 +0.70 −0.90 | 2.696 +0.112 −0.101 | 145 +11 −11 | ok, 316 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 347 transits folded at one period: T0 2455690.54005 ± 0.00246, P 3.6227641 ± 0.0000213 d, 140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.234 +0.329 −0.298 g/cm³, every a/R★ from it): Rp/R★ 0.01268 +0.00083 −0.00080, i 87.84 +1.42 −1.42°, b 0.361 +0.196 −0.227, a/R★ 9.50 +0.78 −0.84.

**Velocities:** no velocities.

![Kepler-501 c folded, Kepler](figures/Kepler-501_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-501 b, Kepler-501 c subtracted; 36,398 points over 52.654 d, white noise 24400 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7470558 d | 2371 | 2.21 | 5.609 | 69 | candidate |
| 5.331883 d | 13170 | 0.479 | 5.498 | 9 | unstable |
| 3.305941 d | 10740 | 0.382 | 5.336 | 16 | candidate |
| 1.184681 d | 3770 | 1.08 | 5.258 | 45 | candidate |
| 1.025075 d | 3045 | 1.5 | 5.058 | 49 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-501 b, Kepler-501 c subtracted; 256,071 points over 1450.04 d, white noise 311 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.249332 d | 146.9 | 0.906 | 6.45 | 14 | candidate |
| 72.15959 d | 166.4 | 5.19 | 6.032 | 15 | candidate |
| 0.9095837 d | 68.62 | 0.272 | 5.322 | 154 | alias |
| 3.070573 d | 55.23 | 1.36 | 5.216 | 294 | alias |
| 1.127658 d | 53.4 | 0.532 | 5.186 | 126 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-501 b, Kepler-501 c subtracted; 292,537 points over 5594.7 d, white noise 312.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.249332 d | 148.6 | 0.904 | 6.518 | 19 | candidate |
| 72.16078 d | 171.4 | 4.79 | 5.965 | 16 | candidate |
| 2.625312 d | 73.98 | 0.645 | 5.204 | 72 | candidate |
| 1.894997 d | 22.65 | 3.95 | 4.631 | 647 | alias |
| 0.9474318 d | 16.5 | 3.16 | 4.263 | 1291 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

