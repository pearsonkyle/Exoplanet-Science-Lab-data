# Kepler-172

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237157751 | 7 | 2 min | 122,049 | 2459391 to 2460533 |
| Kepler | kplr006422155 | 16 | 29 min, 59 s | 260,001 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 15.35 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 1.529 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 3.913 mmag (an upper bound).

## Kepler-172 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 4.07) | — | — | — | — | — | — | — | not run |
| Kepler | 325 | folded (SNR 44.3) | — | 0.02005 +0.00079 −0.00054 | 87.12 +1.94 −2.25 | 0.409 +0.218 −0.263 | 8.13 +0.64 −1.12 | 2.588 +0.056 −0.047 | 402 +32 −21 | ok, 321 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 356 transits folded at one period: T0 2455679.17435 ± 0.00225, P 2.9403077 ± 0.0000161 d, 396 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.329 +0.252 −0.300 g/cm³, every a/R★ from it): Rp/R★ 0.01955 +0.00085 −0.00081, i 88.45 +1.07 −1.75°, b 0.234 +0.216 −0.163, a/R★ 8.47 +0.51 −0.69.

**Velocities:** no useful velocities.

![Kepler-172 b folded, Kepler](figures/Kepler-172_b_kepler_fold.svg)

## Kepler-172 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | folded (SNR 39.5) | — | 0.02150 +0.00061 −0.00050 | 88.52 +1.02 −1.19 | 0.362 +0.213 −0.244 | 14.01 +0.91 −1.66 | 3.328 +0.045 −0.040 | 462 +27 −21 | ok, 150 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 167 transits folded at one period: T0 2455679.31973 ± 0.00286, P 6.3889806 ± 0.0000444 d, 447 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.329 +0.252 −0.300 g/cm³, every a/R★ from it): Rp/R★ 0.02076 +0.00101 −0.00091, i 88.25 +0.78 −0.76°, b 0.440 +0.137 −0.187, a/R★ 14.21 +0.85 −1.16.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 33160 m/s, mass < 382 M Jup (95%), e held.

![Kepler-172 c folded, Kepler](figures/Kepler-172_c_kepler_fold.svg)

## Kepler-172 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 19.2) | — | 0.01863 +0.00109 −0.00090 | 88.74 +0.74 −0.73 | 0.571 +0.170 −0.297 | 25.97 +4.13 −4.58 | 3.646 +0.119 −0.106 | 347 +42 −33 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455671.33768 ± 0.00307, P 14.6271012 ± 0.000109 d, 309 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.329 +0.252 −0.300 g/cm³, every a/R★ from it): Rp/R★ 0.01752 +0.00110 −0.00105, i 88.80 +0.48 −0.39°, b 0.517 +0.128 −0.196, a/R★ 24.68 +1.47 −2.02.

**Velocities:** no useful velocities.

![Kepler-172 d folded, Kepler](figures/Kepler-172_d_kepler_fold.svg)

## Kepler-172 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 17.6) | — | 0.02365 +0.00146 −0.00142 | 88.93 +0.29 −0.30 | 0.814 +0.062 −0.107 | 43.56 +8.76 −6.93 | 3.837 +0.159 −0.160 | 559 +71 −65 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455687.48590 ± 0.00285, P 35.1181731 ± 0.000243 d, 451 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.329 +0.252 −0.300 g/cm³, every a/R★ from it): Rp/R★ 0.02362 +0.00089 −0.00086, i 88.96 +0.10 −0.14°, b 0.807 +0.036 −0.035, a/R★ 44.25 +2.64 −3.62.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 30850 m/s, mass < 733.4 M Jup (95%), e held.

![Kepler-172 e folded, Kepler](figures/Kepler-172_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-172 b, Kepler-172 c, Kepler-172 d, Kepler-172 e subtracted; 121,512 points over 1142.48 d, white noise 15770 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.78874 d | 4359 | 3.37 | 6.483 | 7 | candidate |
| 51.1569 d | 5671 | 3.1 | 6.37 | 5 | candidate |
| 78.75301 d | 7175 | 2.63 | 6.176 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 0.8771788 d | 1478 | 0.917 | 6.043 | 194 | candidate |
| 60.58507 d | 5298 | 4.72 | 6.042 | 3 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-172 b, Kepler-172 c, Kepler-172 d, Kepler-172 e subtracted; 259,284 points over 1426.41 d, white noise 304.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.98303 d | 273.7 | 3.22 | 6.378 | 10 | candidate |
| 74.06429 d | 515.7 | 0.637 | 6.336 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 8, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.1σ) |
| 35.65599 d | 252 | 1.31 | 5.831 | 10 | residue (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 16, 9.6σ; another planet's transit or a gap's edge?)) |
| 72.84906 d | 203.4 | 2.82 | 5.356 | 14 | candidate |
| 21.39972 d | 173.9 | 1.15 | 5.183 | 20 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-172 b, Kepler-172 c, Kepler-172 d, Kepler-172 e subtracted; 380,901 points over 5568.62 d, white noise 328.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.06391 d | 496.7 | 0.691 | 6.529 | 5 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 8, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ) |
| 35.66069 d | 248.5 | 1.46 | 6.514 | 28 | residue (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 16, 10.9σ; another planet's transit or a gap's edge?)) |
| 46.50613 d | 263.5 | 1.12 | 5.75 | 14 | candidate (single event: one transit carries 55% of the SNR²) |
| 64.60247 d | 161.7 | 4.18 | 5.634 | 17 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 9, 6.1σ; another planet's transit or a gap's edge?)) |
| 72.84675 d | 178.3 | 3.41 | 5.371 | 16 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

