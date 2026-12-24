# Kepler-1185

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121121775 | 9 | 30 min, 2 min, 3 min | 136,810 | 2458683 to 2460533 |
| Kepler | kplr004247991 | 16 | 29 min, 59 s | 276,993 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 4.808 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1185 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | folded (SNR 12.2) | — | 0.01805 +0.00131 −0.00129 | 89.21 +0.03 −0.03 | 0.954 +0.006 −0.007 | 69.20 +2.52 −2.29 | 4.090 +0.162 −0.157 | 326 +49 −45 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455649.21630 ± 0.00296, P 104.3526982 ± 0.00075 d, 206 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (55 velocities: Gaia RVS, 55): the sets are too coarse for this planet: K < 1813 m/s, mass < 42.26 M Jup (95%), e held.

![Kepler-1185 b folded, Kepler](figures/Kepler-1185_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1185 b subtracted; 136,220 points over 1849.75 d, white noise 3572 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.52598 d | 4110 | 3.08 | 13.51 | 3 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 19, 7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.9σ (5698 and 2038 ppm): an eclipsing binary at 171.0520 d?) |
| 64.99756 d | 3910 | 4.3 | 12.77 | 3 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 25, 8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.2σ; odd/even depths differ by 10.1σ (8397 and 1777 ppm): an eclipsing binary at 129.9951 d?) |
| 98.74266 d | 4392 | 3.62 | 12.75 | 2 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 16, 4.2σ; another planet's transit or a gap's edge?)) |
| 59.60606 d | 3459 | 4.3 | 12.12 | 3 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 27, 4.5σ; another planet's transit or a gap's edge?)) |
| 73.89168 d | 4358 | 3.34 | 12.09 | 2 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 22, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1185 b subtracted; 275,983 points over 1426.42 d, white noise 89.13 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.781 d | 385.5 | 1.84 | 19.63 | 11 | unstable (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 161.9; odd/even depths differ by 4.3σ; odd/even depths differ by 4.8σ (317 and 509 ppm): an eclipsing binary at 195.5620 d?) |
| 70.08342 d | 360.7 | 2.5 | 19.05 | 10 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 206.9; odd/even depths differ by 5.6σ; odd/even depths differ by 5.3σ (477 and 275 ppm): an eclipsing binary at 140.1668 d?; odd/even transits offset by -12.2 min (3.1σ): an eccentric eclipsing binary at 140.1668 d?) |
| 92.3893 d | 492.1 | 3.67 | 18.47 | 5 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 122.1; odd/even depths differ by 7.3σ; odd/even depths differ by 6.0σ (368 and 667 ppm): an eclipsing binary at 184.7786 d?) |
| 96.74704 d | 368.8 | 2.36 | 17.82 | 9 | alias (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 234.0; odd/even depths differ by 19.4σ; odd/even depths differ by 19.5σ (50 and 870 ppm): an eclipsing binary at 193.4941 d?) |
| 90.09032 d | 361.4 | 1.95 | 17.72 | 10 | alias (single event: one transit carries 91% of the SNR²; inconsistent depths: χ²/dof 212.6; odd/even depths differ by 10.9σ; odd/even depths differ by 9.9σ (644 and 217 ppm): an eclipsing binary at 180.1806 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1185 b subtracted; 412,203 points over 5568.63 d, white noise 93.43 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.80213 d | 378.8 | 2.1 | 17.53 | 11 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 15, 41.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.1σ; odd/even depths differ by 22.1σ (1137 and 82 ppm): an eclipsing binary at 175.6043 d?) |
| 96.9377 d | 349.9 | 2 | 17.21 | 13 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 167.6; odd/even depths differ by 18.5σ; odd/even depths differ by 18.4σ (79 and 864 ppm): an eclipsing binary at 193.8754 d?) |
| 76.95642 d | 223.3 | 4.54 | 16.49 | 14 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 48.3; odd/even depths differ by 19.1σ; odd/even depths differ by 18.9σ (556 and 27 ppm): an eclipsing binary at 153.9128 d?) |
| 93.39383 d | 303.8 | 1.98 | 16.11 | 14 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 163.6; odd/even depths differ by 15.1σ; odd/even depths differ by 15.1σ (104 and 708 ppm): an eclipsing binary at 186.7877 d?) |
| 86.19837 d | 237.2 | 3.26 | 16.05 | 13 | candidate (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 87.7; odd/even depths differ by 13.4σ; odd/even depths differ by 13.2σ (435 and 43 ppm): an eclipsing binary at 172.3967 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

