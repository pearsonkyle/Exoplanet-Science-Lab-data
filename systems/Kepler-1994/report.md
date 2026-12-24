# Kepler-1994

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273043474 | 9 | 30 min, 2 min | 127,430 | 2458683 to 2460559 |
| Kepler | kplr009602613 | 21 | 29 min, 59 s | 404,241 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.092 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 14.82 mmag (an upper bound).

## Kepler-1994 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 1.78) | — | — | — | — | — | — | — | not run |
| Kepler | 231 | folded (SNR 12.9) | — | 0.00511 +0.00026 −0.00027 | 87.15 +0.80 −0.55 | 0.544 +0.091 −0.148 | 10.90 +0.42 −0.43 | 2.725 +0.238 −0.167 | 26 +3 −3 | ok, 230 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 255 transits folded at one period: T0 2455690.98074 ± 0.0024, P 4.6122200 ± 0.0000261 d, 25.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 707.4 m/s, mass < 5.356 M Jup (95%), e held.

![Kepler-1994 b folded, Kepler](figures/Kepler-1994_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1994 b subtracted; 126,885 points over 1875.82 d, white noise 2147 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.07661 d | 1387 | 2.05 | 6.11 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 73.20909 d | 1180 | 1.59 | 6.045 | 4 | candidate |
| 67.35374 d | 1207 | 1.88 | 5.927 | 3 | candidate |
| 58.67861 d | 961.7 | 1.86 | 5.853 | 4 | candidate |
| 1.891224 d | 255.1 | 0.941 | 5.742 | 93 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1994 b subtracted; 402,130 points over 1470.42 d, white noise 61.79 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.29. Listed: 7.57303 d (25.06 ppm, SNR 9.836, 139 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.57303 d | 25.06 | 2.76 | 9.836 | 139 | threshold |
| 15.14579 d | 31.98 | 1.88 | 7.333 | 70 | alias |
| 22.71874 d | 32.24 | 2.53 | 6.962 | 46 | alias |
| 36.25462 d | 40.6 | 2.3 | 6.644 | 28 | candidate (one transit deviates (epoch 27, 7.0σ; another planet's transit or a gap's edge?)) |
| 72.51331 d | 43.65 | 2.7 | 5.923 | 17 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 13, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (74 and 17 ppm): an eclipsing binary at 145.0266 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1994 b subtracted; 529,029 points over 5605.67 d, white noise 64.56 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.21. Listed: 7.57307 d (24.9 ppm, SNR 9.935, 164 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.57307 d | 24.9 | 2.76 | 9.935 | 164 | threshold |
| 22.71874 d | 32.41 | 2.53 | 7.125 | 53 | alias |
| 95.11366 d | 89.17 | 1.32 | 6.658 | 8 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 10, 5.2σ; another planet's transit or a gap's edge?)) |
| 72.51204 d | 45.05 | 2.7 | 6.235 | 21 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 13, 6.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (75 and 20 ppm): an eclipsing binary at 145.0241 d?) |
| 50.22393 d | 45.35 | 1.94 | 5.726 | 25 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

