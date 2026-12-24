# Kepler-502

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159578156 | 2 | 2 min | 35,349 | 2460507 to 2460559 |
| Kepler | kplr008026752 | 18 | 29 min, 59 s | 227,618 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 19.6 ppt. ZTF g: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 6.642 d in 1 of 18 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-502 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 281 | 276 | 8.27 | 0.03296 +0.00032 −0.00027 | 88.78 +0.83 −1.20 | 0.166 +0.149 −0.112 | 7.74 +0.10 −0.27 | 4.322 +0.026 −0.022 | 1086 +21 −18 | ok, not converged, 276 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 27 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 276 times over 4.0 yr; T0 2455687.521464 ± 0.000348, P 4.28687164 ± 3.6e-6 d; χ²ᵣ 1.148, scatter 9.52 min (median error 8.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): -645.5 ± 584 ms/yr (ΔBIC 4.217).

![O − C of Kepler-502 b](figures/Kepler-502_b_oc.svg)

**Velocities:** no velocities.

![Kepler-502 b folded, Kepler](figures/Kepler-502_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-502 b subtracted; 35,168 points over 52.6509 d, white noise 20820 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 2.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.562805 d | 12830 | 0.59 | 5.722 | 7 | candidate |
| 7.034745 d | 7362 | 1.2 | 5.083 | 8 | candidate |
| 3.182749 d | 6033 | 0.848 | 4.788 | 16 | candidate |
| 3.518266 d | 7636 | 0.563 | 4.772 | 14 | alias |
| 2.95257 d | 7260 | 0.531 | 4.731 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-502 b subtracted; 227,070 points over 1459.45 d, white noise 346.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.273836 d | 109.1 | 0.719 | 5.892 | 27 | residue |
| 3.255979 d | 107.7 | 0.558 | 5.871 | 36 | candidate |
| 3.140803 d | 91.56 | 0.714 | 5.757 | 38 | alias |
| 1.408464 d | 57.72 | 0.795 | 5.697 | 84 | alias |
| 0.5832483 d | 50.59 | 0.416 | 5.612 | 201 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-502 b subtracted; 262,313 points over 5594.69 d, white noise 351.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.494989 d | 75.66 | 2.25 | 5.499 | 176 | alias |
| 84.04042 d | 194.6 | 3.64 | 5.44 | 17 | alias |
| 1.709173 d | 39.11 | 1.78 | 5.236 | 742 | alias |
| 1.928864 d | 44.68 | 1.44 | 5.065 | 604 | alias |
| 2.952148 d | 59.77 | 1.19 | 4.994 | 217 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

