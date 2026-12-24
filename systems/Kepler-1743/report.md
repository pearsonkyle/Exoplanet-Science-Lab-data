# Kepler-1743

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290035649 | 11 | 30 min, 10 min, 2 min | 96,260 | 2458683 to 2460559 |
| Kepler | kplr010794087 | 17 | 29 min, 59 s | 149,371 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 2.244 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 19.16 mmag (an upper bound).

## Kepler-1743 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 1.96) | — | — | — | — | — | — | — | not run |
| Kepler | 149 | folded (SNR 20) | — | 0.00640 +0.00017 −0.00017 | 88.97 +0.71 −0.93 | 0.168 +0.140 −0.114 | 9.15 +0.23 −0.30 | 6.315 +0.120 −0.130 | 41 +2 −2 | ok, 156 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455690.40417 ± 0.00575, P 7.6497267 ± 0.000104 d, 39.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 587.8 m/s, mass < 6.66 M Jup (95%), e held.

![Kepler-1743 b folded, Kepler](figures/Kepler-1743_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1743 b subtracted; 95,732 points over 1875.82 d, white noise 1097 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.96203 d | 828.8 | 5.84 | 6.978 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 51.34527 d | 734.3 | 4.15 | 6.866 | 6 | candidate |
| 95.14872 d | 1241 | 4.51 | 6.744 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 60.97792 d | 750.2 | 5.85 | 6.54 | 5 | alias (single event: one transit carries 67% of the SNR²) |
| 99.89534 d | 500 | 7.42 | 5.271 | 4 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 7, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 4.0σ (208 and 1019 ppm): an eclipsing binary at 199.7907 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1743 b subtracted; 148,832 points over 1470.43 d, white noise 75.26 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Listed: 86.74492 d (264.3 ppm, SNR 11.48, 2 transits); 68.27329 d (103.1 ppm, SNR 9.206, 19 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.67358 d | 329.4 | 0.685 | 14.13 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 15, 27.9σ; another planet's transit or a gap's edge?)) |
| 86.74492 d | 264.3 | 0.663 | 11.48 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 16, 31.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.9σ; odd/even depths differ by 12.2σ (73 and 669 ppm): an eclipsing binary at 173.4898 d?) |
| 81.11399 d | 221.4 | 0.704 | 11.1 | 1 | threshold (1 transit with data) |
| 84.66795 d | 215.5 | 0.725 | 10.69 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 17, 31.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.2σ; odd/even depths differ by 6.6σ (352 and 87 ppm): an eclipsing binary at 169.3359 d?) |
| 68.27329 d | 103.1 | 1.94 | 9.206 | 19 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 21, 28.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1743 b subtracted; 244,579 points over 5605.67 d, white noise 76.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.27356 d | 148.6 | 1.03 | 10.02 | 7 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 21, 27.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.8σ; odd/even depths differ by 3.8σ (209 and 95 ppm): an eclipsing binary at 136.5471 d?) |
| 86.75276 d | 133.6 | 1.47 | 8.983 | 14 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 16, 27.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 8.0σ (49 and 302 ppm): an eclipsing binary at 173.5055 d?) |
| 30.03581 d | 96.73 | 0.876 | 8.715 | 10 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 48, 32.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.4σ; odd/even depths differ by 4.2σ (50 and 139 ppm): an eclipsing binary at 60.0716 d?) |
| 88.42057 d | 62.1 | 4.37 | 7.475 | 16 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 16, 8.0σ; another planet's transit or a gap's edge?)) |
| 40.04292 d | 59.31 | 2.14 | 7.18 | 36 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 36, 24.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (25 and 93 ppm): an eclipsing binary at 80.0858 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

