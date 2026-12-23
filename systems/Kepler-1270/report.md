# Kepler-1270

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399826741 | 11 | 30 min, 2 min | 166,115 | 2458683 to 2460559 |
| Kepler | kplr011074835 | 21 | 29 min, 59 s | 464,831 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 4.717 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1270 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 3.09) | — | — | — | — | — | — | — | not run |
| Kepler | 182 | folded (SNR 15.4) | — | 0.00804 +0.00052 −0.00050 | 85.75 +2.75 −1.93 | 0.359 +0.148 −0.232 | 4.79 +0.18 −0.16 | 9.027 +0.575 −0.517 | 65 +9 −8 | ok, 61 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455694.13142 ± 0.00748, P 6.0333817 ± 0.000107 d, 66.3 ppm in the fold.

Kepler fit: 61 of 181 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 1614 m/s, mass < 17.35 M Jup (95%), e held.

![Kepler-1270 b folded, Kepler](figures/Kepler-1270_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1270 b subtracted; 165,325 points over 1875.84 d, white noise 4850 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.44253 d | 1439 | 8.69 | 6.495 | 4 | candidate |
| 90.97914 d | 2131 | 6.21 | 6.371 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 86.57064 d | 1668 | 6.23 | 6.242 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 65.56421 d | 1081 | 9.46 | 5.87 | 6 | candidate |
| 25.37892 d | 838.5 | 6.53 | 5.432 | 11 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1270 b subtracted; 463,124 points over 1459.46 d, white noise 156 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.49297 d | 91.76 | 8.16 | 7.483 | 22 | candidate |
| 90.51744 d | 111.8 | 7.51 | 6.59 | 13 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 16, 13.6σ; another planet's transit or a gap's edge?)) |
| 7.825939 d | 45.39 | 3.94 | 6.371 | 135 | candidate |
| 26.11546 d | 49.43 | 11.2 | 6.359 | 39 | candidate |
| 3.739525 d | 15.29 | 10.5 | 5.159 | 284 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1270 b subtracted; 628,655 points over 5594.69 d, white noise 625.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.20504 d | 176.8 | 1.57 | 8.081 | 36 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 42, 15.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (86 and 261 ppm): an eclipsing binary at 68.4101 d?) |
| 49.49777 d | 88.75 | 8.82 | 7.875 | 28 | candidate |
| 90.51851 d | 110.4 | 7.51 | 6.799 | 18 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 16, 14.4σ; another planet's transit or a gap's edge?)) |
| 26.11527 d | 49.97 | 11.2 | 6.697 | 49 | alias |
| 24.74587 d | 53.3 | 8.3 | 6.506 | 55 | alias (odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (21 and 89 ppm): an eclipsing binary at 49.4917 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

