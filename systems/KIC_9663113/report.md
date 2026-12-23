# KIC 9663113

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272844987 | 9 | 30 min, 10 min, 2 min | 83,173 | 2458683 to 2460559 |
| Kepler | kplr009663113 | 21 | 29 min, 59 s | 514,456 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 9.146 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## KIC 9663113 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 1 | 1 | 5.42 | 0.04160 +0.00062 −0.00058 | 89.66 +0.03 −0.03 | 0.755 +0.029 −0.032 | 127.76 +7.13 −6.63 | 24.553 +0.353 −0.310 | 1730 +52 −48 | ok, 1 window |

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.131 +0.020 −0.016 g/cm³, every a/R★ from it): Rp/R★ 0.04147 +0.00054 −0.00055, i 89.68 +0.03 −0.03°, b 0.735 +0.025 −0.031, a/R★ 131.50 +6.29 −5.45.

**Transits and velocities in one fit** (17 velocities: Gaia RVS, 17): the sets are too coarse for this planet: K < 5876 m/s, mass < 300.5 M Jup (95%), e held.

![KIC 9663113 b folded, Kepler](figures/KIC_9663113_b_kepler_fold.svg)

## Kepler-458 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.54) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | 47 | 6.29 | 0.02983 +0.00039 −0.00034 | 88.47 +0.57 −0.50 | 0.390 +0.100 −0.134 | 14.58 +0.70 −0.77 | 10.369 +0.052 −0.045 | 890 +24 −20 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.54; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 15 windows (the model integrates over the longer exposure).

**All missions on one line:** 47 times over 3.9 yr; T0 2455618.749581 ± 0.000602, P 20.74027704 ± 3.1e-5 d; χ²ᵣ 1.083, scatter 7.36 min (median error 6.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1575 ± 5230 ms/yr (ΔBIC 3.752).

![O − C of Kepler-458 c](figures/Kepler-458_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.131 +0.020 −0.016 g/cm³, every a/R★ from it): Rp/R★ 0.02976 +0.00037 −0.00036, i 88.37 +0.50 −0.40°, b 0.411 +0.079 −0.112, a/R★ 14.40 +0.69 −0.60.

**Transits and velocities in one fit** (17 velocities: Gaia RVS, 17): the sets are too coarse for this planet: K < 9203 m/s, mass < 157.8 M Jup (95%), e held.

![Kepler-458 c folded, Kepler](figures/Kepler-458_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-458 c, KIC 9663113 b subtracted; 82,742 points over 1875.84 d, white noise 8076 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.52735 d | 3389 | 10.2 | 7.364 | 4 | candidate |
| 96.14999 d | 10280 | 3.41 | 7.008 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 93.65811 d | 7739 | 3.15 | 6.913 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 74.84326 d | 3619 | 10.2 | 6.897 | 3 | alias (single event: one transit carries 57% of the SNR²) |
| 83.79936 d | 7716 | 3.15 | 6.886 | 2 | candidate (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-458 c, KIC 9663113 b subtracted; 513,178 points over 1459.45 d, white noise 183.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.56047 d | 55.54 | 14.3 | 6.866 | 21 | alias (inconsistent depths: χ²/dof 4.3; odd/even depths differ by 3.8σ; odd/even depths differ by 3.6σ (85 and 27 ppm): an eclipsing binary at 99.1209 d?) |
| 99.04667 d | 70.06 | 11.9 | 5.696 | 11 | candidate (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 7.4) |
| 13.83325 d | 24.72 | 12.3 | 5.23 | 73 | residue |
| 19.53581 d | 27.35 | 12.2 | 4.925 | 51 | alias (one transit deviates (epoch 18, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 3.6σ (9 and 49 ppm): an eclipsing binary at 39.0716 d?) |
| 77.16811 d | 57.85 | 10.9 | 4.616 | 12 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 3, 5.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-458 c, KIC 9663113 b subtracted; 595,920 points over 5594.7 d, white noise 196 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.57624 d | 57.01 | 12.1 | 6.237 | 27 | candidate (one transit deviates (epoch 7, 5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.4σ (89 and 28 ppm): an eclipsing binary at 99.1525 d?) |
| 84.15665 d | 73.08 | 12.2 | 5.845 | 13 | alias (single event: one transit carries 60% of the SNR²) |
| 99.05033 d | 68.39 | 12.9 | 5.591 | 13 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 5.7) |
| 86.74848 d | 90.6 | 6.68 | 5.427 | 15 | alias (odd/even transits offset by -199.5 min (4.7σ): an eccentric eclipsing binary at 173.4970 d?) |
| 65.08791 d | 43.42 | 13.2 | 4.366 | 20 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 3, 5.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

