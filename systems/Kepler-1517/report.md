# Kepler-1517

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158555987 | 10 | 2 min | 175,503 | 2458683 to 2460533 |
| Kepler | kplr007515679 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 4.139 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1517 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | folded (SNR 13.4) | — | 0.05047 +0.00352 −0.00318 | 83.06 +0.41 −0.44 | 0.920 +0.014 −0.015 | 7.61 +0.38 −0.39 | 2.848 +0.126 −0.139 | 2547 +368 −311 | ok, 45 windows |
| Kepler | 240 | 216 | 4.52 | 0.05166 +0.00067 −0.00086 | 83.20 +0.21 −0.22 | 0.920 +0.006 −0.007 | 7.77 +0.19 −0.19 | 2.801 +0.022 −0.023 | 2668 +69 −88 | ok, not converged, 216 windows |

TESS: too shallow to time transit by transit; all 53 transits folded at one period: T0 2459608.57431 ± 0.00162, P 5.5460985 ± 0.0000168 d, 2230 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 216 times over 4.0 yr; T0 2455687.495054 ± 0.000237, P 5.54608035 ± 3.2e-6 d; χ²ᵣ 2.119, scatter 8.895 min (median error 4.52 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -391.3 ± 524 ms/yr (ΔBIC 4.195).

![O − C of Kepler-1517 b](figures/Kepler-1517_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 7918 m/s, mass < 102.2 M Jup (95%), e held.

**Long baseline:** 228 times over 15.26 yr (Kepler 216, TESS 12): dP/dt 27.96 ± 63.9 ms/yr (ΔBIC 5.238). No flag.

![All published times of Kepler-1517 b](figures/Kepler-1517_b_baseline.svg)

![Kepler-1517 b folded, TESS](figures/Kepler-1517_b_tess_fold.svg)

![Kepler-1517 b folded, Kepler](figures/Kepler-1517_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1517 b subtracted; 174,745 points over 1849.78 d, white noise 3077 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6542681 d | 524.9 | 5.96 | 12.58 | 387 | threshold |
| 1.268259 d | 526 | 11.9 | 12.37 | 205 | candidate |
| 1.308499 d | 549.9 | 5.89 | 9.311 | 194 | alias (secondary eclipse at phase 0.469, 87% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 2.536532 d | 567.8 | 11.5 | 9.277 | 103 | alias (secondary eclipse at phase 0.472, 85% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 3.804918 d | 588.3 | 13.2 | 8.572 | 70 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1517 b subtracted; 65,087 points over 1470.42 d, white noise 148.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6542636 d | 590.9 | 6.47 | 35.31 | 2077 | threshold |
| 1.308513 d | 598.3 | 6.4 | 25.17 | 1036 | alias (secondary eclipse at phase 0.509, 99% of the transit's depth (SNR 25.0): a companion that bright is a star (eclipsing binary)) |
| 1.26837 d | 372.7 | 12.9 | 22.27 | 1084 | threshold |
| 1.962779 d | 603.5 | 6.41 | 20.72 | 689 | alias (secondary eclipse at phase 0.658, 98% of the transit's depth (SNR 20.3): a companion that bright is a star (eclipsing binary)) |
| 2.617052 d | 620.3 | 6.11 | 17.97 | 511 | alias (secondary eclipse at phase 0.502, 97% of the transit's depth (SNR 17.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1517 b subtracted; 239,858 points over 5579.6 d, white noise 154.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6542561 d | 677.6 | 4.73 | 36.97 | 2450 | variability |
| 1.308517 d | 635.1 | 5.76 | 26.62 | 1227 | variability (secondary eclipse at phase 0.520, 97% of the transit's depth (SNR 26.0): a companion that bright is a star (eclipsing binary)) |
| 1.96276 d | 603 | 6.54 | 21.75 | 816 | threshold (secondary eclipse at phase 0.671, 98% of the transit's depth (SNR 21.3): a companion that bright is a star (eclipsing binary)) |
| 1.268344 d | 463.3 | 5.71 | 19.67 | 1268 | variability |
| 2.617046 d | 626.4 | 6.11 | 18.9 | 608 | alias (secondary eclipse at phase 0.502, 97% of the transit's depth (SNR 18.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

