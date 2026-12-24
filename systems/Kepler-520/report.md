# Kepler-520

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138097531 | 8 | 10 min, 2 min | 87,340 | 2459391 to 2460559 |
| Kepler | kplr006289257 | 23 | 29 min, 59 s | 399,486 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 3.997 ppt. ZTF r: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-520 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 35.6) | — | 0.01414 +0.00028 −0.00028 | 88.56 +0.12 −0.14 | 0.733 +0.031 −0.035 | 29.13 +1.37 −1.41 | 3.622 +0.064 −0.060 | 200 +8 −8 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455697.86425 ± 0.00312, P 19.6740196 ± 0.000145 d, 168 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.134 +0.121 −0.104 g/cm³, every a/R★ from it): Rp/R★ 0.01416 +0.00032 −0.00033, i 88.50 +0.09 −0.09°, b 0.744 +0.021 −0.025, a/R★ 28.52 +0.98 −0.90.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 2419 m/s, mass < 34.99 M Jup (95%), e held.

![Kepler-520 b folded, Kepler](figures/Kepler-520_b_kepler_fold.svg)

## Kepler-520 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.14) | — | — | — | — | — | — | — | not run |
| Kepler | 243 | folded (SNR 33.5) | — | 0.00931 +0.00017 −0.00017 | 89.02 +0.64 −0.74 | 0.203 +0.143 −0.130 | 11.95 +0.28 −0.47 | 3.283 +0.047 −0.040 | 87 +3 −3 | ok, 240 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.14; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 266 transits folded at one period: T0 2455688.87155 ± 0.00287, P 5.2110339 ± 0.0000352 d, 85 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.134 +0.121 −0.104 g/cm³, every a/R★ from it): Rp/R★ 0.00965 +0.00035 −0.00033, i 89.17 +0.55 −0.76°, b 0.171 +0.151 −0.113, a/R★ 11.76 +0.40 −0.37.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 3707 m/s, mass < 34.36 M Jup (95%), e held.

![Kepler-520 c folded, Kepler](figures/Kepler-520_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-520 b, Kepler-520 c subtracted; 86,914 points over 1168.56 d, white noise 2734 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.80823 d | 43780 | 0.94 | 17.01 | 0 |  (0 transits with data) |
| 95.2155 d | 25620 | 0.292 | 13.85 | 0 |  (0 transits with data) |
| 93.24093 d | 25400 | 0.292 | 13.71 | 0 |  (0 transits with data) |
| 74.59163 d | 24070 | 0.322 | 13.18 | 0 |  (0 transits with data) |
| 27.75989 d | 6820 | 0.292 | 8.408 | 3 | candidate (odd/even depths differ by 7.7σ (15317 and 2205 ppm): an eclipsing binary at 55.5198 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-520 b, Kepler-520 c subtracted; 398,413 points over 1470.42 d, white noise 91.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.97124 d | 100.4 | 2.84 | 6.739 | 8 | candidate |
| 4.289824 d | 20.78 | 1.69 | 6.444 | 287 | candidate |
| 10.22043 d | 21.36 | 3.56 | 6.146 | 119 | alias (one transit deviates (epoch 62, 5.8σ; another planet's transit or a gap's edge?)) |
| 2.978712 d | 31.54 | 0.483 | 6.075 | 82 | alias |
| 26.28053 d | 25.69 | 5.59 | 5.968 | 50 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-520 b, Kepler-520 c subtracted; 485,478 points over 5605.67 d, white noise 92.88 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.16304 d | 119 | 0.501 | 5.78 | 11 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 13, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.2σ (186 and 55 ppm): an eclipsing binary at 96.3261 d?) |
| 35.07692 d | 44.41 | 2.02 | 5.149 | 42 | alias |
| 90.22599 d | 75.99 | 1.53 | 4.85 | 13 | alias |
| 85.15654 d | 60.68 | 1.95 | 4.615 | 19 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 7, 7.5σ; another planet's transit or a gap's edge?)) |
| 20.53957 d | 33.43 | 1.43 | 4.199 | 57 | unstable |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

