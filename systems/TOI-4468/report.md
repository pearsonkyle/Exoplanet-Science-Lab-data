# TOI-4468

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441763252 | 38 | 30 min, 2 min | 398,871 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 26 sectors; 5-95 % range 6.756 ppt. ZTF g: no period in 26 seasons, rms beyond its errors 7.07 mmag (an upper bound). ZTF r: 6.374 d in 1 of 26 seasons (not reliable), rms beyond its errors 2.248 mmag (an upper bound).

## TOI-4468 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 305 | 298 | 2.22 | 0.13378 +0.00108 −0.00096 | 89.25 +0.50 −0.62 | 0.129 +0.101 −0.086 | 10.03 +0.09 −0.16 | 2.329 +0.014 −0.012 | 17896 +291 −256 | ok, 149 windows |

TESS fit: 149 of 298 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 298 times over 5.4 yr; T0 2459934.450931 ± 0.000088, P 2.77085880 ± 4.6e-7 d; χ²ᵣ 0.8713, scatter 2.977 min (median error 2.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): 39.01 ± 46.2 ms/yr (ΔBIC 4.983).

![O − C of TOI-4468 b](figures/TOI-4468_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.526 +0.142 −0.194 g/cm³, every a/R★ from it): Rp/R★ 0.13396 +0.00158 −0.00157, i 88.89 +0.66 −0.69°, b 0.196 +0.110 −0.116, a/R★ 10.08 +0.18 −0.27.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 3913 m/s, mass < 23.46 M Jup (95%), e held. The catalogue: K 89.4 m/s, 0.53519445 M Jup, e 0.03.

![TOI-4468 b folded, TESS](figures/TOI-4468_b_tess_fold.svg)

## TOI-4468 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 116 | folded (SNR 15.8) | — | 0.03893 +0.00117 −0.00131 | 89.05 +0.51 −0.38 | 0.310 +0.109 −0.163 | 18.74 +0.65 −0.69 | 2.829 +0.056 −0.056 | 1516 +92 −100 | ok, 115 windows |

TESS: too shallow to time transit by transit; all 150 transits folded at one period: T0 2459669.72009 ± 0.00247, P 7.0139192 ± 0.0000303 d, 1390 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.526 +0.142 −0.194 g/cm³, every a/R★ from it): Rp/R★ 0.04142 +0.00262 −0.00275, i 88.62 +0.77 −0.36°, b 0.449 +0.116 −0.248, a/R★ 18.73 +0.34 −0.49.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 9455 m/s, mass < 80.11 M Jup (95%), e held.

![TOI-4468 c folded, TESS](figures/TOI-4468_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4468 b, TOI-4468 c subtracted; 396,797 points over 1979.42 d, white noise 6639 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 33.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.47505 d | 88730 | 0.677 | 106.4 | 4 | threshold (odd/even depths differ by 55.0σ (112303 and 816 ppm): an eclipsing binary at 160.9501 d?) |
| 89.86925 d | 73500 | 0.713 | 98.67 | 5 | threshold (odd/even depths differ by 136.8σ (214441 and 1079 ppm): an eclipsing binary at 179.7385 d?) |
| 83.39914 d | 51830 | 0.685 | 83.06 | 7 | threshold (odd/even depths differ by 97.2σ (125431 and 2194 ppm): an eclipsing binary at 166.7983 d?) |
| 78.21119 d | 48090 | 0.67 | 79.1 | 7 | threshold (odd/even depths differ by 67.8σ (84086 and 2159 ppm): an eclipsing binary at 156.4224 d?) |
| 79.3183 d | 42630 | 0.731 | 75.37 | 7 | threshold (odd/even depths differ by 53.1σ (65030 and 1993 ppm): an eclipsing binary at 158.6366 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

