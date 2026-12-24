# Kepler-192

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158626833 | 4 | 2 min | 63,712 | 2460313 to 2460559 |
| Kepler | kplr009146018 | 23 | 29 min, 59 s | 536,736 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 10.57 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-192 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.1) | — | — | — | — | — | — | — | not run |
| Kepler | 116 | 109 | 7.95 | 0.02468 +0.00031 −0.00028 | 89.32 +0.44 −0.39 | 0.238 +0.121 −0.151 | 19.89 +0.47 −0.73 | 3.800 +0.029 −0.024 | 609 +15 −14 | ok, 109 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.1; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 109 times over 3.9 yr; T0 2455703.557579 ± 0.000580, P 9.92671109 ± 1.5e-5 d; χ²ᵣ 1.503, scatter 10.51 min (median error 7.95 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2334 ± 2320 ms/yr (ΔBIC 3.167).

![O − C of Kepler-192 b](figures/Kepler-192_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.475 +0.095 −0.112 g/cm³, every a/R★ from it): Rp/R★ 0.02395 +0.00057 −0.00053, i 89.40 +0.35 −0.36°, b 0.209 +0.120 −0.123, a/R★ 19.73 +0.41 −0.51.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 34330 m/s, mass < 465.1 M Jup (95%), e held.

![Kepler-192 b folded, Kepler](figures/Kepler-192_b_kepler_fold.svg)

## Kepler-192 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | 49 | 10.7 | 0.02188 +0.00041 −0.00032 | 89.61 +0.25 −0.25 | 0.224 +0.132 −0.143 | 33.06 +0.77 −1.20 | 4.877 +0.051 −0.046 | 479 +18 −14 | ok, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 14 windows (the model integrates over the longer exposure).

**All missions on one line:** 49 times over 3.9 yr; T0 2455746.197120 ± 0.001210, P 21.22349319 ± 6.5e-5 d; χ²ᵣ 1.509, scatter 15.96 min (median error 10.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4755 ± 10800 ms/yr (ΔBIC 3.599).

![O − C of Kepler-192 c](figures/Kepler-192_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.475 +0.095 −0.112 g/cm³, every a/R★ from it): Rp/R★ 0.02154 +0.00049 −0.00045, i 89.65 +0.24 −0.22°, b 0.202 +0.119 −0.139, a/R★ 32.75 +0.68 −0.85.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 24750 m/s, mass < 425.5 M Jup (95%), e held.

![Kepler-192 c folded, Kepler](figures/Kepler-192_c_kepler_fold.svg)

## Kepler-192 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 14.9) | — | 0.00965 +0.00037 −0.00033 | 89.12 +0.58 −0.52 | 0.226 +0.127 −0.146 | 14.79 +0.41 −0.42 | 3.274 +0.082 −0.099 | 93 +7 −6 | ok, 180 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 198 transits folded at one period: T0 2455694.17782 ± 0.00273, P 6.4702684 ± 0.000042 d, 94.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.475 +0.095 −0.112 g/cm³, every a/R★ from it): Rp/R★ 0.00990 +0.00090 −0.00089, i 89.01 +0.68 −0.83°, b 0.257 +0.213 −0.177, a/R★ 14.84 +0.31 −0.39.

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 24390 m/s, mass < 265.8 M Jup (95%), e held.

![Kepler-192 d folded, Kepler](figures/Kepler-192_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-192 b, Kepler-192 c, Kepler-192 d subtracted; 63,348 points over 246.346 d, white noise 10250 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.51. Listed: 43.05688 d (7327 ppm, SNR 9.043, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.05688 d | 7327 | 4.23 | 9.043 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 17.92314 d | 3461 | 3.44 | 7.061 | 5 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 9, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (6090 and 1756 ppm): an eclipsing binary at 35.8463 d?) |
| 23.9013 d | 5299 | 1.2 | 6.399 | 5 | candidate (single event: one transit carries 64% of the SNR²) |
| 1.413596 d | 1057 | 2.22 | 6.191 | 65 | candidate |
| 33.20771 d | 3476 | 3.58 | 5.618 | 4 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 5, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (5078 and -163 ppm): an eclipsing binary at 66.4154 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-192 b, Kepler-192 c, Kepler-192 d subtracted; 535,386 points over 1459.45 d, white noise 203.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.110739 d | 47.6 | 1.45 | 6.38 | 268 | alias |
| 0.8609031 d | 20.67 | 1.45 | 6.082 | 1278 | alias (inconsistent depths: χ²/dof 1.2) |
| 0.7387664 d | 33.27 | 0.445 | 5.832 | 459 | alias |
| 2.051197 d | 41.83 | 0.769 | 5.803 | 163 | candidate (inconsistent depths: χ²/dof 1.7) |
| 3.498743 d | 49.14 | 0.894 | 5.665 | 99 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-192 b, Kepler-192 c, Kepler-192 d subtracted; 598,912 points over 5594.69 d, white noise 204.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.38226 d | 140.4 | 3.38 | 6.746 | 16 | candidate |
| 19.41148 d | 64.1 | 2.64 | 5.304 | 66 | residue |
| 23.86777 d | 67.14 | 2.83 | 5.199 | 51 | candidate |
| 48.84231 d | 65.5 | 5.21 | 5.033 | 28 | candidate |
| 33.16511 d | 87.91 | 1.79 | 4.842 | 42 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

