# Kepler-526

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273377282 | 9 | 30 min, 2 min, 3 min | 118,183 | 2458683 to 2460559 |
| Kepler | kplr010290666 | 16 | 29 min, 59 s | 172,324 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 4.965 ppt. ZTF g: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 18 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-526 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 178 | folded (SNR 57.2) | — | 0.01431 +0.00017 −0.00020 | 89.48 +0.37 −0.53 | 0.096 +0.096 −0.068 | 10.63 +0.13 −0.16 | 3.955 +0.042 −0.037 | 205 +5 −6 | ok, 178 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 199 transits folded at one period: T0 2455687.40045 ± 0.0035, P 5.4584968 ± 0.000045 d, 206 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 6327 m/s, mass < 62.59 M Jup (95%), e held.

![Kepler-526 b folded, Kepler](figures/Kepler-526_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-526 b subtracted; 117,640 points over 1875.84 d, white noise 4866 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.00404 d | 3347 | 2.02 | 6.573 | 3 | alias (single event: one transit carries 50% of the SNR²) |
| 46.94752 d | 2207 | 2.6 | 6.412 | 5 | candidate |
| 71.39999 d | 3624 | 2.21 | 6.318 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 56.03518 d | 2336 | 2.61 | 5.885 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 77.7428 d | 2149 | 2.02 | 5.686 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-526 b subtracted; 171,935 points over 1470.42 d, white noise 121.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Listed: 6.866905 d (37.95 ppm, SNR 9.294, 144 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.866905 d | 37.95 | 3.75 | 9.294 | 144 | threshold |
| 3.433427 d | 21.04 | 3.86 | 7.35 | 284 | alias (odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (5 and 38 ppm): an eclipsing binary at 6.8669 d?) |
| 13.73389 d | 36.52 | 4.36 | 6.856 | 73 | alias |
| 2.54116 d | 14.43 | 3.92 | 5.918 | 389 | alias |
| 4.334355 d | 36.72 | 0.914 | 5.64 | 21 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-526 b subtracted; 289,590 points over 5605.67 d, white noise 124.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.4. Listed: 6.866885 d (36.87 ppm, SNR 9.409, 174 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.866885 d | 36.87 | 4.08 | 9.409 | 174 | threshold |
| 77.29878 d | 132.7 | 1.52 | 6.043 | 16 | alias |
| 19.33382 d | 47.48 | 1.63 | 4.472 | 62 | alias |
| 46.089 d | 68.78 | 1.64 | 4.431 | 27 | alias |
| 35.0491 d | 65.67 | 1.49 | 4.38 | 34 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

