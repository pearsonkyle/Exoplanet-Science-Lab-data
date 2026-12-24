# Kepler-363

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258349590 | 9 | 30 min, 2 min | 125,620 | 2458683 to 2460533 |
| Kepler | kplr006021193 | 17 | 29 min, 59 s | 274,237 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 5.208 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-363 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 64 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 260 | folded (SNR 10.6) | — | 0.00720 +0.00041 −0.00041 | 84.43 +0.89 −0.72 | 0.639 +0.064 −0.088 | 6.57 +0.28 −0.24 | 3.284 +0.231 −0.189 | 52 +6 −6 | ok, 258 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 288 transits folded at one period: T0 2455672.54444 ± 0.00319, P 3.6145968 ± 0.0000278 d, 46.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.406 +0.041 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.00937 +0.00108 −0.00125, i 82.74 +0.82 −0.57°, b 0.827 +0.054 −0.085, a/R★ 6.54 +0.21 −0.22.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 2508 m/s, mass < 21.66 M Jup (95%), e held.

![Kepler-363 b folded, Kepler](figures/Kepler-363_b_kepler_fold.svg)

## Kepler-363 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 18.3) | — | 0.01028 +0.00034 −0.00034 | 87.18 +0.54 −0.45 | 0.527 +0.063 −0.085 | 10.74 +0.48 −0.43 | 4.636 +0.126 −0.129 | 106 +7 −7 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455674.94285 ± 0.00414, P 7.5423416 ± 0.0000752 d, 96.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.406 +0.041 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.00825 +0.00090 −0.00080, i 86.56 +0.80 −0.59°, b 0.640 +0.101 −0.137, a/R★ 10.69 +0.35 −0.35.

**Transits and velocities in one fit** (33 velocities: Gaia RVS, 33): the sets are too coarse for this planet: K < 4200 m/s, mass < 48.1 M Jup (95%), e held.

![Kepler-363 c folded, Kepler](figures/Kepler-363_c_kepler_fold.svg)

## Kepler-363 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 1.57) | — | — | — | — | — | — | — | not run |
| Kepler | 82 | folded (SNR 24.2) | — | 0.01173 +0.00028 −0.00029 | 89.24 +0.51 −0.54 | 0.193 +0.125 −0.126 | 14.49 +0.31 −0.44 | 6.233 +0.085 −0.110 | 138 +7 −7 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455667.16671 ± 0.00565, P 11.9320865 ± 0.000162 d, 131 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.406 +0.041 −0.039 g/cm³, every a/R★ from it): Rp/R★ 0.01107 +0.00058 −0.00058, i 89.18 +0.58 −0.68°, b 0.211 +0.162 −0.148, a/R★ 14.51 +0.47 −0.48.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 1987 m/s, mass < 25.32 M Jup (95%), e held.

![Kepler-363 d folded, Kepler](figures/Kepler-363_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-363 b, Kepler-363 c, Kepler-363 d subtracted; 125,051 points over 1849.77 d, white noise 5467 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.87892 d | 2119 | 7.35 | 7.89 | 4 | alias (single event: one transit carries 60% of the SNR²) |
| 91.09488 d | 2107 | 9.48 | 7.698 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 84.08141 d | 2793 | 2.68 | 7.247 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 88.8952 d | 2450 | 6.77 | 7.036 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 60.72754 d | 2050 | 6.19 | 6.961 | 3 | alias (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-363 b, Kepler-363 c, Kepler-363 d subtracted; 273,361 points over 1437.38 d, white noise 155.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.77763 d | 262.4 | 2.05 | 8.289 | 9 | threshold (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 23.7; odd/even depths differ by 7.0σ; odd/even depths differ by 7.1σ (640 and 130 ppm): an eclipsing binary at 199.5553 d?) |
| 49.86147 d | 180.3 | 1.67 | 7.529 | 18 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 23, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (254 and 105 ppm): an eclipsing binary at 99.7229 d?) |
| 33.26427 d | 83.15 | 3.19 | 6.255 | 30 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 6.4) |
| 63.10794 d | 113.8 | 2.51 | 5.455 | 15 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 18, 11.6σ; another planet's transit or a gap's edge?)) |
| 26.69577 d | 79.66 | 2.13 | 5.23 | 34 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 43, 13.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (132 and 18 ppm): an eclipsing binary at 53.3915 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-363 b, Kepler-363 c, Kepler-363 d subtracted; 398,489 points over 5579.6 d, white noise 167.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.78112 d | 239.5 | 2.41 | 8.675 | 12 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 18.5; odd/even depths differ by 6.9σ; odd/even depths differ by 6.9σ (552 and 125 ppm): an eclipsing binary at 199.5622 d?) |
| 90.28938 d | 194.7 | 2.41 | 8.038 | 11 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 12, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 67.7133 d | 189.4 | 1.96 | 7 | 17 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 17, 12.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (305 and 47 ppm): an eclipsing binary at 135.4266 d?) |
| 29.58196 d | 79.61 | 2.6 | 5.861 | 40 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 39, 12.7σ; another planet's transit or a gap's edge?)) |
| 30.65051 d | 54.76 | 4.65 | 5.234 | 38 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

