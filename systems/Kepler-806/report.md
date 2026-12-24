# Kepler-806

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272172942 | 9 | 30 min, 2 min | 131,306 | 2458683 to 2460559 |
| Kepler | kplr008700771 | 18 | 29 min, 59 s | 140,200 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 1.833 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-806 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | part by part | — | 0.01911 +0.00092 −0.00098 | 87.63 +0.75 −0.52 | 0.444 +0.081 −0.130 | 10.75 +0.45 −0.40 | 5.328 +0.206 −0.150 | 365 +36 −36 | ok, 29 windows |
| Kepler | 153 | folded (SNR 27.4) | — | 0.00730 +0.00017 −0.00018 | 87.67 +0.66 −0.52 | 0.435 +0.080 −0.110 | 10.69 +0.45 −0.41 | 5.266 +0.110 −0.114 | 53 +2 −3 | ok, 150 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458724.72757 ± null, P 8.1812647 ± 0.00385 d, 111 ppm in the fold.

Kepler: too shallow to time transit by transit; all 163 transits folded at one period: T0 2455691.25041 ± 0.00474, P 8.0921735 ± 0.0000903 d, 49.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 750.3 m/s, mass < 7.473 M Jup (95%), e held.

![Kepler-806 b folded, TESS](figures/Kepler-806_b_tess_fold.svg)

![Kepler-806 b folded, Kepler](figures/Kepler-806_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-806 b subtracted; 127,697 points over 1869.06 d, white noise 1930 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.75898 d | 1577 | 1.6 | 7.089 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 90.96869 d | 1482 | 1.73 | 6.937 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 82.69881 d | 1482 | 1.73 | 6.937 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 60.6458 d | 1482 | 1.73 | 6.937 | 2 | alias (single event: one transit carries 65% of the SNR²) |
| 79.10321 d | 1167 | 1.73 | 6.629 | 3 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-806 b subtracted; 139,658 points over 1470.43 d, white noise 63.75 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Listed: 87.4833 d (169.2 ppm, SNR 10.54, 2 transits); 51.0309 d (103.6 ppm, SNR 9.41, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.8873 d | 218.3 | 0.895 | 11.36 | 1 | threshold (1 transit with data) |
| 72.47278 d | 145.7 | 0.917 | 10.69 | 1 |  (1 transit with data) |
| 73.96386 d | 174.7 | 0.773 | 10.68 | 1 |  (1 transit with data) |
| 87.4833 d | 169.2 | 0.817 | 10.54 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 16, 20.8σ; another planet's transit or a gap's edge?)) |
| 51.0309 d | 103.6 | 0.96 | 9.41 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 28, 17.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-806 b subtracted; 263,383 points over 5599.92 d, white noise 64.53 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.35044 d | 41.71 | 1.63 | 6.485 | 48 | alias |
| 45.77877 d | 31.78 | 3.79 | 6.023 | 30 | alias (one transit deviates (epoch 1, 4.3σ; another planet's transit or a gap's edge?)) |
| 82.18406 d | 45.7 | 3.06 | 5.992 | 17 | candidate |
| 31.58945 d | 24.24 | 4.28 | 5.944 | 44 | alias |
| 29.72458 d | 20.13 | 5.05 | 5.86 | 50 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

