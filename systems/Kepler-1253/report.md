# Kepler-1253

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164557694 | 13 | 30 min, 2 min | 171,374 | 2458683 to 2460559 |
| Kepler | kplr010453588 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 13 sectors; 5-95 % range 3.044 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1253 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.59) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | folded (SNR 15.2) | — | 0.01186 +0.00048 −0.00048 | 88.97 +0.06 −0.06 | 0.862 +0.018 −0.019 | 47.81 +1.89 −1.88 | 5.842 +0.236 −0.251 | 141 +12 −11 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 21 transits folded at one period: T0 2455682.15702 ± 0.00491, P 68.8865153 ± 0.000796 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 1147 m/s, mass < 22.97 M Jup (95%), e held.

![Kepler-1253 b folded, Kepler](figures/Kepler-1253_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1253 b subtracted; 170,614 points over 1875.82 d, white noise 3221 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.89523 d | 1801 | 6.08 | 8.628 | 2 | residue (single event: one transit carries 77% of the SNR²) |
| 94.45682 d | 1414 | 5.15 | 8.163 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 65.48298 d | 1254 | 5.15 | 7.435 | 3 | unstable (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 27, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (2175 and 765 ppm): an eclipsing binary at 130.9660 d?) |
| 63.60006 d | 1245 | 5.16 | 7.333 | 3 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 28, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (737 and 2175 ppm): an eclipsing binary at 127.2001 d?) |
| 96.98097 d | 1488 | 5.16 | 7.331 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 7, -2.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (805 and 2175 ppm): an eclipsing binary at 193.9619 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1253 b subtracted; 65,053 points over 1470.42 d, white noise 91.42 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.99357 d | 92.87 | 2.13 | 7.551 | 17 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 16, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.3σ (52 and 133 ppm): an eclipsing binary at 155.9871 d?) |
| 65.23783 d | 74.53 | 2.5 | 7.479 | 22 | unstable (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 19, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 46.17696 d | 69.63 | 1.97 | 7.157 | 30 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 27, 12.5σ; another planet's transit or a gap's edge?)) |
| 33.72702 d | 57.75 | 1.92 | 6.847 | 41 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 37, 12.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (84 and 30 ppm): an eclipsing binary at 67.4540 d?) |
| 55.39145 d | 68.34 | 2.27 | 6.777 | 25 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 22, 12.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1253 b subtracted; 235,667 points over 5605.67 d, white noise 94.27 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.73. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.23769 d | 74.82 | 2.5 | 7.59 | 28 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 19, 11.4σ; another planet's transit or a gap's edge?)) |
| 77.99356 d | 92.24 | 1.99 | 7.386 | 23 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 16, 10.5σ; another planet's transit or a gap's edge?)) |
| 53.88154 d | 47.19 | 4.5 | 6.825 | 31 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 23, 11.6σ; another planet's transit or a gap's edge?)) |
| 63.40294 d | 62.95 | 2.92 | 6.765 | 23 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 19, 11.6σ; another planet's transit or a gap's edge?)) |
| 60.94236 d | 48.01 | 4.33 | 6.68 | 28 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 20, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (27 and 71 ppm): an eclipsing binary at 121.8847 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

