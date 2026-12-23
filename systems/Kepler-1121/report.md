# Kepler-1121

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28230581 | 12 | 30 min, 2 min, 3 min | 163,537 | 2458683 to 2460584 |
| Kepler | kplr010617017 | 21 | 29 min, 59 s | 404,239 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.541 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-1121 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 84 | folded (SNR 21.4) | — | 0.00885 +0.00028 −0.00027 | 88.99 +0.56 −0.51 | 0.313 +0.135 −0.170 | 17.61 +0.65 −0.80 | 5.463 +0.147 −0.169 | 78 +5 −5 | ok, 83 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455687.34092 ± 0.00457, P 13.1515627 ± 0.000142 d, 80.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (53 velocities: Gaia RVS, 53): the sets are too coarse for this planet: K < 934.9 m/s, mass < 13 M Jup (95%), e held.

![Kepler-1121 b folded, Kepler](figures/Kepler-1121_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1121 b subtracted; 162,865 points over 1900.95 d, white noise 2585 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5364529 d | 113.4 | 3.86 | 8.615 | 571 | variability (one transit deviates (epoch 3438, 3.9σ; another planet's transit or a gap's edge?)) |
| 1.071955 d | 133.1 | 4.7 | 8.031 | 287 | variability (one transit deviates (epoch 1763, 5.4σ; another planet's transit or a gap's edge?)) |
| 85.33695 d | 2102 | 2.12 | 8.029 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 1.607847 d | 136.8 | 5.34 | 7.259 | 191 | candidate |
| 3.218748 d | 172.8 | 5.59 | 6.695 | 96 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1121 b subtracted; 402,024 points over 1470.42 d, white noise 73.18 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.99751 d | 92.06 | 2.37 | 7.926 | 17 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 19, 11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.6σ (145 and 59 ppm): an eclipsing binary at 115.9950 d?) |
| 86.16195 d | 72.98 | 4.84 | 7.417 | 13 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 13, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (112 and 42 ppm): an eclipsing binary at 172.3239 d?) |
| 78.79608 d | 87.55 | 2.62 | 6.971 | 13 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 14, 11.6σ; another planet's transit or a gap's edge?)) |
| 36.38601 d | 43.51 | 5.19 | 6.805 | 29 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 31, 10.2σ; another planet's transit or a gap's edge?)) |
| 41.42328 d | 54.33 | 2.71 | 6.324 | 27 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 27, 12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (79 and 28 ppm): an eclipsing binary at 82.8466 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1121 b subtracted; 564,889 points over 5630.8 d, white noise 77.03 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.38746 d | 42.11 | 5.68 | 7.2 | 38 | candidate (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 31, 10.3σ; another planet's transit or a gap's edge?)) |
| 64.27476 d | 75.06 | 2.66 | 6.926 | 19 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 18, 12.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (30 and 114 ppm): an eclipsing binary at 128.5495 d?) |
| 89.92023 d | 59.78 | 5.79 | 6.485 | 17 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 12, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (29 and 92 ppm): an eclipsing binary at 179.8405 d?) |
| 87.03282 d | 70.68 | 2.71 | 6.185 | 16 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 13, 13.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (129 and 13 ppm): an eclipsing binary at 174.0656 d?) |
| 47.0636 d | 57.92 | 2.39 | 6.18 | 29 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 24, 12.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ (34 and 92 ppm): an eclipsing binary at 94.1272 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

