# Kepler-387

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158559417 | 4 | 2 min | 64,514 | 2460313 to 2460559 |
| Kepler | kplr009209624 | 19 | 29 min, 59 s | 201,194 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 9.906 ppt. ZTF r: 2.798 d in 1 of 8 seasons (not reliable), rms beyond its errors 4.918 mmag (an upper bound).

## Kepler-387 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 187 | folded (SNR 14.8) | — | 0.00944 +0.00043 −0.00047 | 87.46 +0.65 −0.42 | 0.566 +0.077 −0.135 | 12.69 +0.54 −0.46 | 3.408 +0.266 −0.192 | 89 +8 −9 | ok, 185 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455696.18929 ± 0.00264, P 6.7916272 ± 0.0000425 d, 85.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.852 +0.102 −0.086 g/cm³, every a/R★ from it): Rp/R★ 0.00950 +0.00065 −0.00064, i 87.35 +0.60 −0.49°, b 0.593 +0.090 −0.128, a/R★ 12.76 +0.49 −0.45.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 36610 m/s, mass < 391.9 M Jup (95%), e held.

![Kepler-387 b folded, Kepler](figures/Kepler-387_b_kepler_fold.svg)

## Kepler-387 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.81) | — | — | — | — | — | — | — | not run |
| Kepler | 107 | folded (SNR 11.1) | — | 0.00977 +0.00050 −0.00050 | 87.66 +0.20 −0.19 | 0.749 +0.038 −0.044 | 18.30 +0.76 −0.65 | 3.350 +0.167 −0.183 | 95 +10 −9 | ok, 107 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 116 transits folded at one period: T0 2455697.31411 ± 0.00322, P 11.8376890 ± 0.0000905 d, 79 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.852 +0.102 −0.086 g/cm³, every a/R★ from it): Rp/R★ 0.00994 +0.00064 −0.00069, i 87.74 +0.27 −0.24°, b 0.733 +0.056 −0.075, a/R★ 18.48 +0.71 −0.65.

**Transits and velocities in one fit** (3 velocities: Gaia RVS, 3): the sets are too coarse for this planet: K < 42740 m/s, mass < 609.5 M Jup (95%), e held.

![Kepler-387 c folded, Kepler](figures/Kepler-387_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-387 b, Kepler-387 c subtracted; 64,133 points over 246.344 d, white noise 10440 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.31222 d | 4925 | 4.21 | 7.153 | 3 | candidate (single event: one transit carries 81% of the SNR²) |
| 54.05485 d | 9554 | 1.34 | 7.046 | 2 | untested (single event: one transit carries 55% of the SNR²) |
| 20.51184 d | 2794 | 5.58 | 6.529 | 5 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (1021 and 4704 ppm): an eclipsing binary at 41.0237 d?) |
| 13.94654 d | 2090 | 5.71 | 6.503 | 8 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 6.3) |
| 29.79627 d | 2872 | 4.51 | 5.95 | 4 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-387 b, Kepler-387 c subtracted; 200,424 points over 1459.46 d, white noise 172.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.490698 d | 33.33 | 0.617 | 5.48 | 66 | alias |
| 2.642178 d | 36 | 0.819 | 5.191 | 37 | candidate |
| 2.429877 d | 34.23 | 0.808 | 5.11 | 41 | alias |
| 0.7775836 d | 26.55 | 0.43 | 5.1 | 127 | alias |
| 4.164455 d | 36.22 | 1.17 | 5.035 | 125 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-387 b, Kepler-387 c subtracted; 264,658 points over 5594.69 d, white noise 174.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.23032 d | 88.38 | 2.66 | 4.933 | 23 | alias |
| 41.08916 d | 66.13 | 3.19 | 4.653 | 32 | candidate |
| 29.79955 d | 51.13 | 3.83 | 4.643 | 43 | alias |
| 65.57435 d | 95.28 | 2.02 | 4.517 | 21 | alias |
| 27.01179 d | 77.67 | 1.28 | 4.493 | 40 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

