# Kepler-164

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158561894 | 5 | 2 min | 78,900 | 2460313 to 2460559 |
| Kepler | kplr010460984 | 18 | 29 min, 59 s | 197,688 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 11.1 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 6.054 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-164 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 254 | folded (SNR 16.1) | — | 0.01287 +0.00056 −0.00049 | 86.02 +0.24 −0.25 | 0.847 +0.021 −0.023 | 12.19 +0.51 −0.50 | 1.758 +0.081 −0.079 | 166 +15 −12 | ok, 252 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 274 transits folded at one period: T0 2455695.73586 ± 0.00157, P 5.0350543 ± 0.0000188 d, 127 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.396 +0.165 −0.155 g/cm³, every a/R★ from it): Rp/R★ 0.01261 +0.00106 −0.00117, i 85.89 +0.27 −0.23°, b 0.886 +0.028 −0.040, a/R★ 12.32 +0.47 −0.47 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 77560 m/s, mass < 1058 M Jup (95%), e held.

![Kepler-164 b folded, Kepler](figures/Kepler-164_b_kepler_fold.svg)

## Kepler-164 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | folded (SNR 51.4) | — | 0.02282 +0.00036 −0.00032 | 88.00 +0.18 −0.17 | 0.712 +0.030 −0.036 | 20.41 +0.99 −0.83 | 3.008 +0.064 −0.056 | 521 +17 −14 | ok, 114 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455699.30269 ± 0.00267, P 10.9457694 ± 0.0000694 d, 464 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.396 +0.165 −0.155 g/cm³, every a/R★ from it): Rp/R★ 0.02251 +0.00048 −0.00049, i 88.09 +0.17 −0.17°, b 0.690 +0.033 −0.040, a/R★ 20.68 +0.78 −0.80 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 74210 m/s, mass < 1481 M Jup (95%), e held.

![Kepler-164 c folded, Kepler](figures/Kepler-164_c_kepler_fold.svg)

## Kepler-164 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 28.4) | — | 0.02170 +0.00050 −0.00046 | 88.82 +0.08 −0.08 | 0.810 +0.021 −0.023 | 39.18 +1.72 −1.64 | 3.517 +0.084 −0.073 | 471 +22 −20 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 49 transits folded at one period: T0 2455692.45378 ± 0.00299, P 28.9868803 ± 0.000206 d, 383 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.396 +0.165 −0.155 g/cm³, every a/R★ from it): Rp/R★ 0.02172 +0.00046 −0.00048, i 88.84 +0.07 −0.08°, b 0.801 +0.021 −0.022, a/R★ 39.58 +1.50 −1.53 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 65390 m/s, mass < 2079 M Jup (95%), e held.

![Kepler-164 d folded, Kepler](figures/Kepler-164_d_kepler_fold.svg)

## Kepler-164 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 13 | 13 | 10.1 | 0.02957 +0.00071 −0.00070 | 89.45 +0.03 −0.03 | 0.833 +0.016 −0.019 | 86.55 +3.53 −3.30 | 5.069 +0.118 −0.107 | 874 +42 −41 | ok, 13 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 13 times over 3.6 yr; T0 2455712.079691 ± 0.026300, P 94.90271182 ± 5.7e-3 d; χ²ᵣ 270.6, scatter 113.2 min (median error 10.1 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): 2729000 ± 901000 ms/yr (ΔBIC -2479).

![O − C of Kepler-164 e](figures/Kepler-164_e_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.396 +0.165 −0.155 g/cm³, every a/R★ from it): Rp/R★ 0.02938 +0.00066 −0.00063, i 89.45 +0.03 −0.03°, b 0.833 +0.017 −0.017, a/R★ 87.27 +3.31 −3.36 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 67730 m/s, mass < 4844 M Jup (95%), e held.

![Kepler-164 e folded, Kepler](figures/Kepler-164_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-164 b, Kepler-164 c, Kepler-164 d, Kepler-164 e subtracted; 78,438 points over 246.343 d, white noise 11860 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.738115 d | 3563 | 0.568 | 5.77 | 25 | alias |
| 2.15866 d | 1920 | 0.931 | 5.644 | 49 | candidate |
| 30.57848 d | 2656 | 4.42 | 5.413 | 5 | unstable |
| 1.54947 d | 1966 | 0.502 | 5.009 | 69 | candidate |
| 2.96867 d | 2259 | 0.582 | 4.56 | 39 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-164 b, Kepler-164 c, Kepler-164 d, Kepler-164 e subtracted; 197,236 points over 1459.45 d, white noise 210.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.45335 d | 111.5 | 3.34 | 6.653 | 30 | residue |
| 35.07298 d | 76.19 | 4.72 | 6.185 | 39 | candidate |
| 1.274028 d | 52.21 | 0.375 | 6.051 | 76 | alias |
| 14.22068 d | 92.54 | 1.25 | 5.922 | 52 | alias |
| 0.9051168 d | 37.23 | 0.499 | 5.868 | 106 | alias (inconsistent depths: χ²/dof 1.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-164 b, Kepler-164 c, Kepler-164 d, Kepler-164 e subtracted; 275,641 points over 5594.69 d, white noise 213.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.45349 d | 120.1 | 3.08 | 6.813 | 32 | residue |
| 35.07159 d | 93.42 | 3.15 | 6.143 | 41 | alias |
| 61.47793 d | 101 | 4.61 | 6.069 | 24 | alias |
| 34.54162 d | 103.6 | 2.6 | 5.98 | 40 | alias |
| 14.22068 d | 88.91 | 1.35 | 5.89 | 80 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

