# TOI-2238

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 231077395 | 43 | 30 min, 10 min, 2 min | 353,694 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 43 sectors; 5-95 % range 1.265 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2238 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 294 | folded (SNR 26.6) | — | 0.01634 +0.00054 −0.00052 | 86.58 +1.34 −1.07 | 0.448 +0.110 −0.161 | 7.51 +0.41 −0.43 | 3.173 +0.072 −0.098 | 267 +18 −17 | ok, 146 windows |

TESS: too shallow to time transit by transit; all 360 transits folded at one period: T0 2459687.31879 ± 0.00275, P 3.3904817 ± 0.0000119 d, 268 ppm in the fold.

TESS fit: 146 of 292 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 1188 m/s, mass < 10.12 M Jup (95%), e held.

![TOI-2238 b folded, TESS](figures/TOI-2238_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2238 b subtracted; 351,803 points over 2720.49 d, white noise 671.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.59745 d | 280.3 | 7.94 | 7.638 | 8 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 24, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (101 and 392 ppm): an eclipsing binary at 191.1949 d?) |
| 85.66396 d | 255.7 | 6.45 | 6.942 | 11 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 27, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (398 and 89 ppm): an eclipsing binary at 171.3279 d?) |
| 48.86846 d | 215.3 | 4.13 | 6.931 | 23 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 48, 10.6σ; another planet's transit or a gap's edge?)) |
| 68.02315 d | 210.5 | 7.35 | 6.647 | 13 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 21.3; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (107 and 316 ppm): an eclipsing binary at 136.0463 d?) |
| 82.66138 d | 221 | 7.48 | 6.519 | 12 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 28, 13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (81 and 338 ppm): an eclipsing binary at 165.3228 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

