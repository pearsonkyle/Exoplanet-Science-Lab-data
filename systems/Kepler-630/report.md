# Kepler-630

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138216186 | 8 | 2 min | 147,674 | 2459391 to 2460559 |
| Kepler | kplr004841374 | 13 | 29 min, 59 s | 101,988 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 8.504 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-630 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 7 | 7 | 8.73 | 0.02776 +0.00044 −0.00045 | 89.59 +0.04 −0.04 | 0.660 +0.036 −0.041 | 93.10 +3.86 −3.75 | 10.443 +0.129 −0.128 | 770 +24 −25 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 3.5 yr; T0 2455649.502671 ± 0.002000, P 161.47434756 ± 8.7e-4 d; χ²ᵣ 0.229, scatter 3.625 min (median error 8.73 min). No flag.

![O − C of Kepler-630 b](figures/Kepler-630_b_oc.svg)

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 14330 m/s, mass < 509 M Jup (95%), e held.

![Kepler-630 b folded, Kepler](figures/Kepler-630_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-630 b subtracted; 147,134 points over 1168.55 d, white noise 9787 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.38635 d | 9900 | 0.758 | 6.174 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 51.08238 d | 4007 | 2.35 | 5.904 | 4 | alias |
| 78.87861 d | 3336 | 2.55 | 5.359 | 4 | candidate |
| 76.86274 d | 4856 | 1.55 | 5.295 | 3 | candidate |
| 1.278829 d | 1164 | 0.512 | 5.204 | 160 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-630 b subtracted; 101,713 points over 1459.45 d, white noise 172.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.20427 d | 94.4 | 1.03 | 6.125 | 9 | alias |
| 10.59899 d | 75.72 | 1.12 | 5.83 | 26 | candidate |
| 12.94717 d | 68.57 | 1.68 | 5.715 | 76 | alias |
| 31.09252 d | 108.2 | 1.6 | 5.693 | 31 | candidate |
| 1.38644 d | 39.1 | 0.519 | 5.609 | 27 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-630 b subtracted; 248,866 points over 5594.69 d, white noise 175.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.74354 d | 77.37 | 3.57 | 5.372 | 29 | alias |
| 36.73481 d | 110.2 | 1.44 | 5.229 | 34 | alias |
| 97.7981 d | 158.6 | 2.16 | 5.129 | 11 | alias |
| 20.64301 d | 101.5 | 1.01 | 5.083 | 14 | alias |
| 90.54308 d | 110.7 | 3.54 | 5.083 | 12 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

