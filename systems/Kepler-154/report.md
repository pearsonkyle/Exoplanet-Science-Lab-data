# Kepler-154

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416282268 | 6 | 2 min | 95,546 | 2459744 to 2460559 |
| Kepler | kplr011709124 | 25 | 29 min, 59 s | 577,871 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 14.91 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 2.327 mmag (an upper bound).

## Kepler-154 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | folded (SNR 23) | — | 0.02392 +0.00183 −0.00178 | 88.96 +0.39 −0.39 | 0.805 +0.078 −0.171 | 44.33 +12.08 −8.87 | 3.629 +0.144 −0.151 | 572 +91 −82 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455688.07576 ± 0.00298, P 33.0406304 ± 0.000234 d, 456 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.068 +0.088 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.02651 +0.00089 −0.00087, i 88.78 +0.05 −0.10°, b 0.842 +0.019 −0.015, a/R★ 39.50 +1.06 −2.17 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 62850 m/s, mass < 1961 M Jup (95%), e held.

![Kepler-154 b folded, Kepler](figures/Kepler-154_b_kepler_fold.svg)

## Kepler-154 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | 20 | 16.5 | 0.02753 +0.00093 −0.00067 | 89.67 +0.23 −0.28 | 0.354 +0.220 −0.244 | 61.82 +3.75 −7.56 | 7.425 +0.123 −0.121 | 758 +52 −36 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.8 yr; T0 2455635.125825 ± 0.002500, P 62.30236988 ± 4.0e-4 d; χ²ᵣ 1.128, scatter 29.51 min (median error 16.5 min). No flag.

No period stands out in the O − C.

Period change (not significant): -89150 ± 77600 ms/yr (ΔBIC 1.505).

![O − C of Kepler-154 c](figures/Kepler-154_c_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.068 +0.088 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.02786 +0.00069 −0.00065, i 89.64 +0.09 −0.13°, b 0.382 +0.106 −0.094, a/R★ 60.29 +1.62 −3.31 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 38660 m/s, mass < 1233 M Jup (95%), e held.

![Kepler-154 c folded, Kepler](figures/Kepler-154_c_kepler_fold.svg)

## Kepler-154 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | 64 | 5.4 | 0.03628 +0.00054 −0.00034 | 89.59 +0.29 −0.42 | 0.210 +0.188 −0.146 | 29.42 +0.61 −1.77 | 5.418 +0.036 −0.034 | 1316 +39 −25 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 20 windows (the model integrates over the longer exposure).

**All missions on one line:** 64 times over 3.9 yr; T0 2455813.389471 ± 0.000567, P 20.54982601 ± 2.5e-5 d; χ²ᵣ 1.776, scatter 7.351 min (median error 5.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 4809 ± 4830 ms/yr (ΔBIC 2.402).

![O − C of Kepler-154 d](figures/Kepler-154_d_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.068 +0.088 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.03563 +0.00066 −0.00057, i 89.59 +0.28 −0.39°, b 0.206 +0.175 −0.139, a/R★ 28.78 +0.77 −1.58 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 49870 m/s, mass < 1041 M Jup (95%), e held.

![Kepler-154 d folded, Kepler](figures/Kepler-154_d_kepler_fold.svg)

## Kepler-154 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 324 | folded (SNR 26.8) | — | 0.01407 +0.00053 −0.00050 | 88.13 +1.25 −1.82 | 0.328 +0.237 −0.215 | 9.82 +0.64 −1.10 | 2.913 +0.091 −0.085 | 198 +15 −14 | ok, 161 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 348 transits folded at one period: T0 2455695.20950 ± 0.00259, P 3.9327612 ± 0.0000242 d, 195 ppm in the fold.

Kepler fit: 161 of 322 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.068 +0.088 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.01186 +0.00122 −0.00134, i 88.15 +1.23 −1.26°, b 0.305 +0.205 −0.202, a/R★ 9.56 +0.26 −0.52 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 65960 m/s, mass < 709.8 M Jup (95%), e held.

![Kepler-154 e folded, Kepler](figures/Kepler-154_e_kepler_fold.svg)

## Kepler-154 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 14.7) | — | 0.01222 +0.00049 −0.00052 | 89.02 +0.68 −0.84 | 0.293 +0.203 −0.201 | 16.87 +0.92 −1.56 | 4.321 +0.162 −0.149 | 149 +12 −12 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455693.98537 ± 0.00377, P 9.9193769 ± 0.0000888 d, 140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 1.068 +0.088 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.01469 +0.00117 −0.00120, i 88.86 +0.64 −0.58°, b 0.351 +0.166 −0.198, a/R★ 17.71 +0.47 −0.97 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 63610 m/s, mass < 1040 M Jup (95%), e held.

![Kepler-154 f folded, Kepler](figures/Kepler-154_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-154 b, Kepler-154 c, Kepler-154 d, Kepler-154 e, Kepler-154 f subtracted; 95,001 points over 815.204 d, white noise 15330 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.60739 d | 8559 | 0.526 | 5.89 | 8 | alias |
| 8.688672 d | 4999 | 0.751 | 5.681 | 16 | candidate |
| 27.04536 d | 5039 | 3.29 | 5.497 | 3 | candidate (single event: one transit carries 60% of the SNR²) |
| 6.760512 d | 3659 | 1.13 | 5.316 | 17 | candidate |
| 15.10016 d | 3527 | 2.5 | 5.174 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-154 b, Kepler-154 c, Kepler-154 d, Kepler-154 e, Kepler-154 f subtracted; 576,383 points over 1459.46 d, white noise 305.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.50208 d | 102.2 | 0.442 | 6.655 | 143 | alias |
| 3.113384 d | 38.55 | 2.95 | 5.943 | 413 | alias |
| 1.856851 d | 44.22 | 1.35 | 5.848 | 551 | alias |
| 2.443101 d | 30.05 | 3.65 | 5.787 | 518 | alias |
| 2.174588 d | 63.99 | 0.743 | 5.773 | 165 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-154 b, Kepler-154 c, Kepler-154 d, Kepler-154 e, Kepler-154 f subtracted; 671,669 points over 5594.69 d, white noise 326.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.96597 d | 123.5 | 4.39 | 5.909 | 29 | alias |
| 29.95026 d | 114.8 | 2.89 | 5.609 | 44 | alias |
| 25.64413 d | 120.1 | 2.16 | 5.258 | 53 | alias |
| 38.99716 d | 88.73 | 4.96 | 4.999 | 35 | alias |
| 13.51382 d | 75.14 | 2.41 | 4.957 | 103 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

