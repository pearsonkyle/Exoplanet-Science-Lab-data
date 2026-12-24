# Kepler-1816

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27911400 | 5 | 2 min | 84,658 | 2460313 to 2460584 |
| Kepler | kplr012121570 | 21 | 29 min, 59 s | 414,457 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 11.83 ppt. ZTF g: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 7.49 d in 2 of 19 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-1816 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 11 | 18 | 0.02669 +0.00083 −0.00088 | 89.66 +0.04 −0.03 | 0.665 +0.041 −0.049 | 113.51 +4.58 −4.29 | 4.815 +0.152 −0.147 | 712 +45 −46 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.5 yr; T0 2455730.678172 ± 0.003260, P 91.50038889 ± 6.8e-4 d; χ²ᵣ 0.4638, scatter 11.76 min (median error 18 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5844 ± 128000 ms/yr (ΔBIC 2.396).

![O − C of Kepler-1816 b](figures/Kepler-1816_b_oc.svg)

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 38150 m/s, mass < 1396 M Jup (95%), e held.

![Kepler-1816 b folded, Kepler](figures/Kepler-1816_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1816 b subtracted; 84,208 points over 271.472 d, white noise 11950 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 4.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.65396 d | 6372 | 1.17 | 6.127 | 5 | candidate |
| 7.64076 d | 4646 | 0.583 | 5.623 | 16 | candidate |
| 63.98332 d | 7233 | 1.3 | 5.578 | 3 | candidate |
| 17.87077 d | 5855 | 0.697 | 5.54 | 8 | candidate |
| 66.07234 d | 5018 | 3.28 | 5.23 | 2 | untested (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1816 b subtracted; 413,378 points over 1426.42 d, white noise 295 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.14254 d | 267.8 | 0.974 | 6.458 | 6 | alias |
| 47.75681 d | 225.5 | 1.37 | 5.953 | 21 | candidate |
| 9.320265 d | 127.5 | 0.795 | 5.685 | 27 | alias |
| 3.144796 d | 78.72 | 0.678 | 5.625 | 81 | alias |
| 14.33898 d | 145.1 | 0.843 | 5.45 | 18 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1816 b subtracted; 497,758 points over 5619.82 d, white noise 306.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.14289 d | 230.9 | 1.27 | 6.323 | 25 | candidate |
| 77.76585 d | 326.4 | 0.958 | 6.119 | 5 | alias |
| 47.75669 d | 228.4 | 1.37 | 5.981 | 21 | alias |
| 30.89985 d | 244.6 | 0.763 | 5.96 | 14 | candidate |
| 64.13961 d | 253.9 | 1.65 | 5.923 | 18 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

