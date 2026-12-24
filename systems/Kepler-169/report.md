# Kepler-169

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120689253 | 8 | 2 min | 141,564 | 2459391 to 2460533 |
| Kepler | kplr005689351 | 16 | 29 min, 59 s | 276,436 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 15.04 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 7.607 mmag (an upper bound). ZTF r: 5.977 d in 1 of 9 seasons (not reliable), rms beyond its errors 4.436 mmag (an upper bound).

## Kepler-169 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 290 | folded (SNR 22.2) | — | 0.01328 +0.00039 −0.00040 | 88.92 +0.72 −0.72 | 0.220 +0.140 −0.147 | 11.67 +0.33 −0.35 | 2.095 +0.058 −0.066 | 176 +11 −10 | ok, 288 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 318 transits folded at one period: T0 2455678.57457 ± 0.00171, P 3.2505864 ± 0.0000135 d, 179 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.927 +0.170 −0.218 g/cm³, every a/R★ from it): Rp/R★ 0.01499 +0.00090 −0.00115, i 87.77 +1.01 −0.45°, b 0.462 +0.096 −0.207, a/R★ 11.78 +0.22 −0.30 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 7740 m/s, mass < 51.62 M Jup (95%), e held.

![Kepler-169 b folded, Kepler](figures/Kepler-169_b_kepler_fold.svg)

## Kepler-169 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 153 | folded (SNR 21.4) | — | 0.01494 +0.00039 −0.00040 | 89.55 +0.30 −0.43 | 0.135 +0.131 −0.089 | 17.55 +0.48 −0.46 | 2.694 +0.075 −0.069 | 223 +12 −12 | ok, 151 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 168 transits folded at one period: T0 2455680.19221 ± 0.00234, P 6.1954458 ± 0.0000353 d, 210 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.927 +0.170 −0.218 g/cm³, every a/R★ from it): Rp/R★ 0.01735 +0.00067 −0.00078, i 88.85 +0.55 −0.43°, b 0.358 +0.140 −0.170, a/R★ 18.11 +0.34 −0.46 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 9971 m/s, mass < 84.2 M Jup (95%), e held.

![Kepler-169 c folded, Kepler](figures/Kepler-169_c_kepler_fold.svg)

## Kepler-169 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 113 | folded (SNR 21.2) | — | 0.01556 +0.00045 −0.00050 | 89.20 +0.41 −0.33 | 0.312 +0.109 −0.158 | 22.04 +0.73 −0.73 | 2.784 +0.073 −0.063 | 242 +14 −15 | ok, 113 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 127 transits folded at one period: T0 2455679.43668 ± 0.00236, P 8.3481756 ± 0.0000478 d, 244 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.927 +0.170 −0.218 g/cm³, every a/R★ from it): Rp/R★ 0.01711 +0.00078 −0.00094, i 89.08 +0.48 −0.33°, b 0.357 +0.121 −0.188, a/R★ 22.09 +0.42 −0.56 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 8021 m/s, mass < 73.85 M Jup (95%), e held.

![Kepler-169 d folded, Kepler](figures/Kepler-169_d_kepler_fold.svg)

## Kepler-169 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 5.02) | — | — | — | — | — | — | — | not run |
| Kepler | 71 | folded (SNR 38.2) | — | 0.02425 +0.00048 −0.00052 | 88.86 +0.13 −0.11 | 0.608 +0.040 −0.051 | 30.63 +1.14 −1.11 | 2.834 +0.063 −0.058 | 588 +23 −25 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455682.39912 ± 0.00246, P 13.7670686 ± 0.0000823 d, 546 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.927 +0.170 −0.218 g/cm³, every a/R★ from it): Rp/R★ 0.02434 +0.00082 −0.00065, i 88.85 +0.08 −0.07°, b 0.619 +0.034 −0.033, a/R★ 30.84 +0.58 −0.79 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 12360 m/s, mass < 142.4 M Jup (95%), e held.

![Kepler-169 e folded, Kepler](figures/Kepler-169_e_kepler_fold.svg)

## Kepler-169 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | 11 | 6.67 | 0.02950 +0.00058 −0.00058 | 89.88 +0.08 −0.07 | 0.214 +0.115 −0.137 | 105.18 +2.48 −3.01 | 6.346 +0.096 −0.080 | 870 +34 −34 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 11 times over 3.6 yr; T0 2455804.132172 ± 0.003690, P 87.09079311 ± 6.5e-4 d; χ²ᵣ 7.862, scatter 34.48 min (median error 6.67 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -90010 ± 131000 ms/yr (ΔBIC -1.331).

![O − C of Kepler-169 f](figures/Kepler-169_f_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 2.927 +0.170 −0.218 g/cm³, every a/R★ from it): Rp/R★ 0.02935 +0.00063 −0.00070, i 89.90 +0.06 −0.06°, b 0.196 +0.099 −0.115, a/R★ 105.49 +2.00 −2.69 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 9768 m/s, mass < 218.2 M Jup (95%), e held.

![Kepler-169 f folded, Kepler](figures/Kepler-169_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-169 b, Kepler-169 c, Kepler-169 d, Kepler-169 e, Kepler-169 f subtracted; 140,976 points over 1142.48 d, white noise 12560 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.55224 d | 7953 | 3.94 | 8.005 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 55.34808 d | 5313 | 4.68 | 7.783 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 57.24029 d | 5491 | 5.08 | 7.654 | 3 | alias (single event: one transit carries 68% of the SNR²) |
| 72.89846 d | 6208 | 5.04 | 7.3 | 2 | alias (single event: one transit carries 80% of the SNR²) |
| 97.19638 d | 5880 | 5.08 | 7.147 | 3 | alias (single event: one transit carries 81% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-169 b, Kepler-169 c, Kepler-169 d, Kepler-169 e, Kepler-169 f subtracted; 275,630 points over 1426.42 d, white noise 204.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.98863 d | 87.71 | 6.26 | 7.605 | 39 | alias (one transit deviates (epoch 25, 7.2σ; another planet's transit or a gap's edge?)) |
| 90.39058 d | 290.3 | 3.33 | 7.532 | 8 | unstable (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 10.8) |
| 63.36475 d | 137 | 5.01 | 5.892 | 14 | alias (inconsistent depths: χ²/dof 5.4; odd/even depths differ by 3.8σ) |
| 61.84414 d | 161.3 | 3.17 | 5.64 | 16 | candidate (inconsistent depths: χ²/dof 4.9) |
| 25.98348 d | 101.1 | 3.46 | 5.639 | 36 | alias (one transit deviates (epoch 25, 5.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-169 b, Kepler-169 c, Kepler-169 d, Kepler-169 e, Kepler-169 f subtracted; 416,664 points over 5568.63 d, white noise 229.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.67889 d | 231.6 | 3.24 | 7.823 | 16 | residue (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 15, 6.9σ; another planet's transit or a gap's edge?)) |
| 95.2491 d | 123.3 | 8.31 | 6.988 | 13 | alias (inconsistent depths: χ²/dof 9.1) |
| 39.7108 d | 97.85 | 5.71 | 6.29 | 28 | candidate (one transit deviates (epoch 16, 5.3σ; another planet's transit or a gap's edge?)) |
| 61.8713 d | 100.8 | 6.89 | 6.192 | 20 | alias (inconsistent depths: χ²/dof 5.9) |
| 62.50333 d | 123.5 | 4.98 | 5.931 | 19 | candidate (one transit deviates (epoch 9, 3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

