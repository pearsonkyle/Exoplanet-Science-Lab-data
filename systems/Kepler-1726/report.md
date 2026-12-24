# Kepler-1726

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164721250 | 11 | 30 min, 2 min | 169,375 | 2458683 to 2460559 |
| Kepler | kplr009266431 | 17 | 29 min, 59 s | 91,075 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 6.509 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 13.61 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 8.13 mmag (an upper bound).

## Kepler-1726 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 65.6) | — | 0.02583 +0.00042 −0.00038 | 88.83 +0.08 −0.08 | 0.747 +0.024 −0.027 | 36.67 +1.38 −1.30 | 2.696 +0.060 −0.047 | 667 +22 −19 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455698.80212 ± 0.00228, P 18.3962684 ± 0.0000997 d, 581 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 10360 m/s, mass < 135.7 M Jup (95%), e held.

![Kepler-1726 b folded, Kepler](figures/Kepler-1726_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1726 b subtracted; 168,680 points over 1875.84 d, white noise 6684 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.22642 d | 6162 | 1.81 | 9.212 | 3 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 16, 3.1σ; another planet's transit or a gap's edge?)) |
| 87.8165 d | 5841 | 1.55 | 8.888 | 3 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 8, -4.5σ; another planet's transit or a gap's edge?)) |
| 98.8788 d | 8425 | 1.67 | 8.855 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 63.86776 d | 3913 | 1.54 | 8.077 | 6 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 17, 5.0σ; another planet's transit or a gap's edge?)) |
| 66.82695 d | 6776 | 1.54 | 8.047 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 24, -2.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1726 b subtracted; 90,770 points over 1459.45 d, white noise 145.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5312736 d | 315.1 | 0.371 | 10.8 | 38 | threshold (inconsistent depths: χ²/dof 13.7; odd/even depths differ by 8.6σ; odd/even depths differ by 13.4σ (577 and 15 ppm): an eclipsing binary at 1.0625 d?) |
| 83.52852 d | 133.1 | 3.93 | 9.446 | 17 | threshold (inconsistent depths: χ²/dof 12.3) |
| 0.8173441 d | 314.3 | 0.359 | 8.551 | 25 | threshold (inconsistent depths: χ²/dof 7.1) |
| 0.6334418 d | 275.9 | 0.359 | 8.524 | 32 | threshold (inconsistent depths: χ²/dof 13.6; odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (175 and 382 ppm): an eclipsing binary at 1.2669 d?) |
| 0.5517069 d | 226 | 0.376 | 7.717 | 36 | threshold (inconsistent depths: χ²/dof 18.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1726 b subtracted; 259,476 points over 5594.69 d, white noise 147.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.52829 d | 133.3 | 3.93 | 9.47 | 20 | alias (inconsistent depths: χ²/dof 10.7) |
| 79.81516 d | 179.2 | 1.94 | 8.675 | 19 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 6.0) |
| 68.00269 d | 138.9 | 2.45 | 8.485 | 24 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 7.0) |
| 41.76954 d | 75.22 | 4.17 | 7.507 | 38 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 5.2; odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (118 and 31 ppm): an eclipsing binary at 83.5391 d?) |
| 59.41669 d | 138.9 | 1.76 | 7.411 | 26 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 11, 10.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

