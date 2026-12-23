# Kepler-431

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123231081 | 8 | 30 min, 2 min | 119,443 | 2458683 to 2460533 |
| Kepler | kplr007582689 | 24 | 29 min, 59 s | 453,667 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 2.266 ppt. ZTF g: no period in 6 seasons, rms beyond its errors 46.65 mmag (an upper bound).

## Kepler-431 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 10.4) | — | 0.00574 +0.00030 −0.00035 | 86.39 +0.62 −0.50 | 0.605 +0.067 −0.089 | 9.60 +0.37 −0.36 | 4.368 +0.252 −0.265 | 33 +4 −4 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 201 transits folded at one period: T0 2455692.12122 ± 0.00438, P 6.8025656 ± 0.0000702 d, 22.7 ppm in the fold.

Kepler fit: 91 of 182 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.360 +0.040 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.00776 +0.00064 −0.00082, i 85.08 +0.46 −0.38°, b 0.824 +0.043 −0.062, a/R★ 9.59 +0.34 −0.39.

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 1452 m/s, mass < 14.49 M Jup (95%), e held.

![Kepler-431 b folded, Kepler](figures/Kepler-431_b_kepler_fold.svg)

## Kepler-431 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 145 | folded (SNR 9.13) | — | 0.00501 +0.00027 −0.00026 | 86.94 +0.44 −0.39 | 0.605 +0.055 −0.073 | 11.30 +0.42 −0.44 | 4.747 +0.207 −0.220 | 25 +3 −3 | ok, 143 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 160 transits folded at one period: T0 2455686.81128 ± 0.00548, P 8.7031215 ± 0.000112 d, 21.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.360 +0.040 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.00448 +0.00075 −0.00072, i 88.09 +1.28 −1.47°, b 0.380 +0.284 −0.258, a/R★ 11.30 +0.40 −0.46.

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 853 m/s, mass < 9.173 M Jup (95%), e held.

![Kepler-431 c folded, Kepler](figures/Kepler-431_c_kepler_fold.svg)

## Kepler-431 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 1.47) | — | — | — | — | — | — | — | not run |
| Kepler | 104 | folded (SNR 11.6) | — | 0.00609 +0.00025 −0.00028 | 87.25 +0.31 −0.27 | 0.668 +0.044 −0.059 | 13.92 +0.51 −0.47 | 4.925 +0.230 −0.210 | 37 +3 −3 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455685.77202 ± 0.00441, P 11.9214733 ± 0.000156 d, 31.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.360 +0.040 −0.042 g/cm³, every a/R★ from it): Rp/R★ 0.00610 +0.00069 −0.00071, i 87.74 +1.00 −0.64°, b 0.548 +0.151 −0.240, a/R★ 13.93 +0.50 −0.56.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 1097 m/s, mass < 12.84 M Jup (95%), e held.

![Kepler-431 d folded, Kepler](figures/Kepler-431_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-431 b, Kepler-431 c, Kepler-431 d subtracted; 118,915 points over 1849.75 d, white noise 2291 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.54372 d | 1709 | 5.12 | 9.222 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 56.74711 d | 1497 | 2.87 | 8.645 | 3 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |
| 58.57878 d | 1077 | 3.7 | 8.103 | 4 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 4.6σ; another planet's transit or a gap's edge?)) |
| 90.79633 d | 1254 | 3.41 | 7.889 | 3 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |
| 72.63707 d | 1254 | 3.41 | 7.889 | 3 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-431 b, Kepler-431 c, Kepler-431 d subtracted; 451,960 points over 1470.43 d, white noise 80.09 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.62934 d | 20.36 | 7.45 | 6.002 | 42 | alias |
| 3.918501 d | 20.17 | 0.98 | 5.672 | 74 | alias (inconsistent depths: χ²/dof 3.0; odd/even depths differ by 3.4σ) |
| 2.297272 d | 12.14 | 1.51 | 5.552 | 540 | alias |
| 4.85949 d | 19.22 | 1.29 | 5.535 | 182 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 302, 15.3σ; another planet's transit or a gap's edge?)) |
| 1.595648 d | 12.42 | 1.03 | 5.53 | 232 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-431 b, Kepler-431 c, Kepler-431 d subtracted; 571,050 points over 5579.6 d, white noise 83.22 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.61195 d | 61.47 | 3.14 | 6.426 | 15 | alias |
| 54.94554 d | 52.19 | 2.58 | 6.342 | 26 | alias |
| 30.62961 d | 20.15 | 7.77 | 6.122 | 49 | alias (one transit deviates (epoch 47, 3.8σ; another planet's transit or a gap's edge?)) |
| 61.22552 d | 25.62 | 9.02 | 5.984 | 22 | alias (odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (40 and 11 ppm): an eclipsing binary at 122.4510 d?) |
| 93.26624 d | 40.22 | 5.86 | 5.849 | 17 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

