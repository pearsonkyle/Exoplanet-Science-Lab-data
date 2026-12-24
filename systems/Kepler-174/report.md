# Kepler-174

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158434144 | 5 | 2 min | 83,525 | 2460313 to 2460559 |
| Kepler | kplr008017703 | 21 | 29 min, 59 s | 478,242 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 9.895 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 9.149 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-174 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 71 | 68 | 5.78 | 0.03013 +0.00042 −0.00043 | 88.83 +0.11 −0.10 | 0.604 +0.034 −0.038 | 29.56 +1.00 −0.92 | 3.014 +0.035 −0.029 | 908 +26 −26 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 68 times over 3.9 yr; T0 2455658.136958 ± 0.000483, P 13.98179113 ± 1.8e-5 d; χ²ᵣ 1.168, scatter 6.549 min (median error 5.78 min). No flag.

No period stands out in the O − C.

Period change (not significant): 704 ± 3010 ms/yr (ΔBIC 4.156).

![O − C of Kepler-174 b](figures/Kepler-174_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.616 +0.225 −0.265 g/cm³, every a/R★ from it): Rp/R★ 0.03082 +0.00046 −0.00052, i 88.84 +0.08 −0.12°, b 0.607 +0.038 −0.034, a/R★ 30.01 +0.84 −1.05.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 32720 m/s, mass < 378.2 M Jup (95%), e held.

![Kepler-174 b folded, Kepler](figures/Kepler-174_b_kepler_fold.svg)

## Kepler-174 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.99) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | 25 | 10.6 | 0.02236 +0.00053 −0.00045 | 89.75 +0.13 −0.11 | 0.284 +0.107 −0.147 | 63.89 +1.85 −2.13 | 5.159 +0.098 −0.089 | 500 +24 −20 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.99; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 25 times over 3.7 yr; T0 2455747.769183 ± 0.001360, P 44.00043475 ± 1.5e-4 d; χ²ᵣ 0.88, scatter 10.3 min (median error 10.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): -8061 ± 23300 ms/yr (ΔBIC 3.099).

![O − C of Kepler-174 c](figures/Kepler-174_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.616 +0.225 −0.265 g/cm³, every a/R★ from it): Rp/R★ 0.02229 +0.00050 −0.00051, i 89.75 +0.14 −0.11°, b 0.280 +0.110 −0.153, a/R★ 64.45 +1.80 −2.25.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 13430 m/s, mass < 200.4 M Jup (95%), e held.

![Kepler-174 c folded, Kepler](figures/Kepler-174_c_kepler_fold.svg)

## Kepler-174 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 4 | 4 | 6.12 | 0.03301 +0.00064 −0.00072 | 89.87 +0.03 −0.02 | 0.456 +0.059 −0.084 | 201.22 +7.18 −6.90 | 8.715 +0.134 −0.121 | 1090 +43 −47 | ok, 4 windows |

**All missions on one line:** 4 times over 2.7 yr; T0 2455691.867650 ± 0.003260, P 247.35499424 ± 2.3e-3 d; χ²ᵣ 2.622, scatter 6.251 min (median error 6.12 min). No flag.

![O − C of Kepler-174 d](figures/Kepler-174_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.616 +0.225 −0.265 g/cm³, every a/R★ from it): Rp/R★ 0.03302 +0.00061 −0.00055, i 89.88 +0.02 −0.02°, b 0.439 +0.063 −0.061, a/R★ 203.76 +5.69 −7.11.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 12300 m/s, mass < 368.7 M Jup (95%), e held.

![Kepler-174 d folded, Kepler](figures/Kepler-174_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-174 b, Kepler-174 c, Kepler-174 d subtracted; 83,061 points over 246.344 d, white noise 10240 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6668036 d | 1615 | 0.329 | 5.835 | 175 | candidate |
| 6.23118 d | 2680 | 1.13 | 5.708 | 18 | candidate (single event: one transit carries 50% of the SNR²) |
| 29.78356 d | 3917 | 1.63 | 5.366 | 5 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 0, 3.6σ; another planet's transit or a gap's edge?)) |
| 30.48655 d | 4470 | 1.24 | 5.326 | 5 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |
| 17.82916 d | 2836 | 1.91 | 5.276 | 8 | candidate (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-174 b, Kepler-174 c, Kepler-174 d subtracted; 476,804 points over 1450.04 d, white noise 208.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.040533 d | 45.74 | 0.454 | 5.994 | 291 | candidate |
| 53.8078 d | 170.8 | 1.62 | 5.935 | 19 | candidate |
| 10.31859 d | 74.28 | 1.58 | 5.848 | 99 | alias |
| 1.760885 d | 42.77 | 0.808 | 5.749 | 171 | alias |
| 4.948636 d | 80.79 | 0.62 | 5.648 | 61 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-174 b, Kepler-174 c, Kepler-174 d subtracted; 559,804 points over 5594.69 d, white noise 212.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.49871 d | 127.9 | 1.29 | 5.133 | 24 | alias |
| 35.23275 d | 125.1 | 1.47 | 4.945 | 30 | alias |
| 36.09597 d | 131.1 | 1.1 | 4.647 | 20 | alias |
| 52.36665 d | 161.6 | 1.17 | 4.619 | 12 | candidate |
| 49.89807 d | 125.6 | 1.64 | 4.574 | 23 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

