# TOI-921

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 278775625 | 43 | 30 min, 2 min | 516,262 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 8.014 d in 15 of 43 sectors; 5-95 % range 3.166 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **8.014 d** (TESS).

## TOI-921 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 188 | folded (SNR 30.1) | — | 0.02772 +0.00058 −0.00057 | 86.41 +0.32 −0.33 | 0.774 +0.027 −0.030 | 12.38 +0.70 −0.63 | 2.141 +0.040 −0.037 | 769 +32 −32 | ok, 188 windows |

TESS: too shallow to time transit by transit; all 242 transits folded at one period: T0 2459688.04972 ± 0.00183, P 5.1287345 ± 0.0000119 d, 658 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 2155 m/s, mass < 20.35 M Jup (95%), e held.

![TOI-921 b folded, TESS](figures/TOI-921_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-921 b subtracted; 513,859 points over 2720.49 d, white noise 1847 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.10433 d | 527.6 | 4.59 | 6.832 | 7 | alias (inconsistent depths: χ²/dof 9.7; odd/even depths differ by 4.6σ; odd/even depths differ by 3.9σ (251 and 857 ppm): an eclipsing binary at 196.2087 d?) |
| 94.71463 d | 580.8 | 2.09 | 5.936 | 10 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 25, 5.9σ; another planet's transit or a gap's edge?)) |
| 80.85973 d | 191.7 | 11.5 | 5.894 | 15 | alias (one transit deviates (epoch 13, 4.1σ; another planet's transit or a gap's edge?)) |
| 54.3971 d | 378.1 | 2.87 | 5.621 | 14 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 44, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 84.16608 d | 450.5 | 2.8 | 5.62 | 10 | candidate (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 10, 6.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

