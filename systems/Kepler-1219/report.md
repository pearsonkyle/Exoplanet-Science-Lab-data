# Kepler-1219

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273046164 | 9 | 30 min, 2 min, 3 min | 118,527 | 2458683 to 2460559 |
| Kepler | kplr010289119 | 20 | 29 min, 59 s | 437,571 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 4.119 ppt. ZTF g: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1219 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 59 | folded (SNR 19.3) | — | 0.01241 +0.00047 −0.00043 | 85.28 +0.34 −0.30 | 0.882 +0.013 −0.016 | 10.72 +0.60 −0.51 | 5.721 +0.177 −0.155 | 154 +12 −11 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455692.72732 ± 0.00487, P 16.1045847 ± 0.000186 d, 109 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 1584 m/s, mass < 23.7 M Jup (95%), e held.

![Kepler-1219 b folded, Kepler](figures/Kepler-1219_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1219 b subtracted; 117,974 points over 1875.84 d, white noise 3579 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.87381 d | 1387 | 4.31 | 6.794 | 6 | candidate |
| 19.58417 d | 780.9 | 6.93 | 6.666 | 13 | candidate |
| 72.99892 d | 1625 | 3.97 | 6.334 | 4 | candidate |
| 32.51046 d | 1168 | 3.37 | 6.251 | 9 | alias |
| 15.33625 d | 753.2 | 5.31 | 5.804 | 14 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1219 b subtracted; 435,396 points over 1459.46 d, white noise 95.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.87634 d | 215.2 | 6.02 | 16.59 | 11 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 94.4; odd/even depths differ by 11.6σ; odd/even depths differ by 11.6σ (343 and 38 ppm): an eclipsing binary at 175.7527 d?) |
| 64.75124 d | 170.9 | 5.74 | 15.27 | 15 | residue (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 83.3; odd/even depths differ by 5.2σ; odd/even depths differ by 5.0σ (115 and 227 ppm): an eclipsing binary at 129.5025 d?) |
| 90.24365 d | 175.8 | 5.32 | 12.29 | 10 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 1, 27.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.8σ; odd/even depths differ by 9.8σ (303 and 21 ppm): an eclipsing binary at 180.4873 d?) |
| 83.35296 d | 146.6 | 5.62 | 10.81 | 10 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 1, 27.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 11.2σ (355 and 36 ppm): an eclipsing binary at 166.7059 d?) |
| 68.07177 d | 122 | 5.13 | 10.64 | 15 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, 28.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (34 and 202 ppm): an eclipsing binary at 136.1435 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1219 b subtracted; 553,370 points over 5594.7 d, white noise 376.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.87716 d | 216.5 | 6 | 17.35 | 15 | candidate (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 74.6; odd/even depths differ by 12.0σ; odd/even depths differ by 12.0σ (344 and 40 ppm): an eclipsing binary at 175.7543 d?) |
| 64.75406 d | 136.6 | 8.78 | 15.48 | 18 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 66.3; odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (96 and 178 ppm): an eclipsing binary at 129.5081 d?) |
| 90.24309 d | 156.3 | 5.32 | 11.33 | 12 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, 23.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.8σ; odd/even depths differ by 8.8σ (266 and 21 ppm): an eclipsing binary at 180.4862 d?) |
| 68.06162 d | 121.9 | 5.08 | 10.99 | 17 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 2, 29.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.3σ (39 and 202 ppm): an eclipsing binary at 136.1232 d?) |
| 55.58343 d | 99.76 | 4.91 | 9.77 | 21 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, 29.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.8σ (47 and 146 ppm): an eclipsing binary at 111.1669 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

