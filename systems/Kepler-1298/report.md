# Kepler-1298

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267667467 | 11 | 30 min, 2 min, 3 min | 131,837 | 2458683 to 2460559 |
| Kepler | kplr011337566 | 22 | 29 min, 59 s | 465,296 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 1.67 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1298 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.86) | — | — | — | — | — | — | — | not run |
| Kepler | 151 | folded (SNR 17.7) | — | 0.00702 +0.00026 −0.00030 | 85.72 +0.66 −0.58 | 0.606 +0.059 −0.075 | 8.11 +0.38 −0.34 | 5.434 +0.244 −0.226 | 49 +4 −4 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.86; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 163 transits folded at one period: T0 2455689.82287 ± 0.00475, P 7.1281752 ± 0.0000798 d, 40.2 ppm in the fold.

Kepler fit: 75 of 150 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (45 velocities: Gaia RVS, 45): the sets are too coarse for this planet: K < 835.1 m/s, mass < 10.12 M Jup (95%), e held.

![Kepler-1298 b folded, Kepler](figures/Kepler-1298_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1298 b subtracted; 131,202 points over 1875.82 d, white noise 1596 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.82065 d | 1100 | 3.51 | 8.196 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 68.56232 d | 922.2 | 3.01 | 7.757 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 54.89565 d | 676.4 | 4.52 | 7.417 | 4 | candidate (single event: one transit carries 58% of the SNR²; odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (969 and 285 ppm): an eclipsing binary at 109.7913 d?) |
| 73.26249 d | 623.5 | 6.88 | 7.042 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 91.02804 d | 815.6 | 2.98 | 6.988 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1298 b subtracted; 463,178 points over 1470.43 d, white noise 63.92 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.09318 d | 373.2 | 0.874 | 21.51 | 4 | residue (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 534.0; odd/even depths differ by 17.7σ; odd/even depths differ by 12.7σ (66 and 553 ppm): an eclipsing binary at 178.1864 d?) |
| 78.03549 d | 362.5 | 0.907 | 21.24 | 5 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 18, 37.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.9σ; odd/even depths differ by 14.3σ (101 and 589 ppm): an eclipsing binary at 156.0710 d?) |
| 95.65507 d | 357.1 | 0.895 | 20.05 | 4 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 37.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.4σ; odd/even depths differ by 14.0σ (567 and 40 ppm): an eclipsing binary at 191.3101 d?) |
| 71.27438 d | 324.6 | 0.894 | 19.78 | 4 | residue (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 574.4; odd/even depths differ by 19.2σ; odd/even depths differ by 12.0σ (147 and 540 ppm): an eclipsing binary at 142.5488 d?) |
| 91.50272 d | 341.3 | 0.868 | 19.4 | 4 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 16, 37.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.1σ; odd/even depths differ by 10.2σ (93 and 458 ppm): an eclipsing binary at 183.0054 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1298 b subtracted; 594,570 points over 5605.67 d, white noise 253.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Listed: 89.07962 d (397.5 ppm, SNR 22.69, 6 transits); 78.0355 d (374.5 ppm, SNR 22.51, 7 transits); 75.5747 d (343.3 ppm, SNR 20.24, 6 transits); 79.19066 d (322.8 ppm, SNR 19.23, 6 transits); 40.94053 d (174.5 ppm, SNR 16.19, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.07962 d | 397.5 | 0.874 | 22.69 | 6 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 16, 35.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.8σ; odd/even depths differ by 13.5σ (123 and 621 ppm): an eclipsing binary at 178.1592 d?) |
| 78.0355 d | 374.5 | 0.836 | 22.51 | 7 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, 40.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.3σ; odd/even depths differ by 15.0σ (100 and 606 ppm): an eclipsing binary at 156.0710 d?) |
| 75.5747 d | 343.3 | 0.681 | 20.24 | 6 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 45.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.1σ; odd/even depths differ by 18.9σ (693 and 54 ppm): an eclipsing binary at 151.1494 d?) |
| 79.19066 d | 322.8 | 0.763 | 19.23 | 6 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, 43.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.6σ; odd/even depths differ by 17.4σ (44 and 610 ppm): an eclipsing binary at 158.3813 d?) |
| 99.99775 d | 405 | 0.824 | 19.12 | 7 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 29.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.8σ (77 and 509 ppm): an eclipsing binary at 199.9955 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

