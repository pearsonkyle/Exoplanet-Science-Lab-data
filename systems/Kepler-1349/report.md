# Kepler-1349

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405719110 | 10 | 30 min, 2 min | 152,375 | 2458683 to 2460559 |
| Kepler | kplr011127479 | 18 | 29 min, 59 s | 376,985 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 1.463 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1349 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 111 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| Kepler | 395 | folded (SNR 17.8) | — | 0.00481 +0.00019 −0.00018 | 87.69 +1.57 −2.45 | 0.198 +0.201 −0.135 | 4.96 +0.27 −0.30 | 3.213 +0.154 −0.166 | 23 +2 −2 | ok, 201 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 433 transits folded at one period: T0 2455689.07570 ± 0.00273, P 2.1282135 ± 0.0000137 d, 22 ppm in the fold.

Kepler fit: 201 of 401 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 424 m/s, mass < 2.93 M Jup (95%), e held.

![Kepler-1349 b folded, Kepler](figures/Kepler-1349_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1349 b subtracted; 151,687 points over 1875.57 d, white noise 1455 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.41485 d | 314.9 | 5.73 | 5.384 | 6 | candidate |
| 30.54433 d | 461.8 | 1.59 | 5.37 | 10 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 53, 12.5σ; another planet's transit or a gap's edge?)) |
| 14.59144 d | 370.3 | 1.28 | 4.68 | 13 | candidate |
| 3.512398 d | 208.5 | 0.717 | 4.48 | 62 | alias |
| 33.40377 d | 388.7 | 1.86 | 4.052 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1349 b subtracted; 375,555 points over 1470.43 d, white noise 50.99 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.08. Listed: 95.0064 d (228.2 ppm, SNR 11.68, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.0064 d | 228.2 | 0.616 | 11.68 | 2 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 15, 17.3σ; another planet's transit or a gap's edge?)) |
| 98.98499 d | 186.1 | 0.677 | 10.32 | 3 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 14, 19.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 8.8σ (48 and 356 ppm): an eclipsing binary at 197.9700 d?) |
| 81.12582 d | 182.1 | 0.53 | 10.2 | 4 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 18, 21.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 7.2σ (46 and 307 ppm): an eclipsing binary at 162.2516 d?) |
| 63.32448 d | 63.18 | 1.87 | 8.232 | 18 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 12.3) |
| 62.26905 d | 67.62 | 1.72 | 8.211 | 17 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 29.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1349 b subtracted; 527,359 points over 5605.67 d, white noise 213.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.01719 d | 127.1 | 0.798 | 7.365 | 4 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 15, 17.0σ; another planet's transit or a gap's edge?)) |
| 43.88235 d | 52.2 | 1.41 | 6.576 | 24 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 29, 5.7σ; another planet's transit or a gap's edge?)) |
| 21.94457 d | 25.34 | 1.83 | 5.398 | 53 | alias |
| 93.32518 d | 49.6 | 1.76 | 5.376 | 12 | candidate |
| 40.67668 d | 43.07 | 1.13 | 5.332 | 15 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 36, 16.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 3.2σ (23 and 74 ppm): an eclipsing binary at 81.3534 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

