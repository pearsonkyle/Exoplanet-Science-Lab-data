# TOI-6707

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 287328202 | 38 | 30 min, 10 min, 2 min, 3 min | 348,205 | 2458354 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 33 sectors; 5-95 % range 3.418 ppt. ZTF: none (south of its sky, or too bright).

## TOI-6707 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 235 | folded (SNR 35.2) | — | 0.03333 +0.00085 −0.00084 | 85.31 +0.87 −0.89 | 0.588 +0.071 −0.083 | 7.18 +0.42 −0.44 | 3.496 +0.076 −0.097 | 1111 +57 −55 | ok, 116 windows |

TESS: too shallow to time transit by transit; all 291 transits folded at one period: T0 2459701.70818 ± 0.00298, P 3.8347577 ± 0.0000147 d, 1060 ppm in the fold.

TESS fit: 116 of 231 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 2748 m/s, mass < 24.52 M Jup (95%), e held.

![TOI-6707 b folded, TESS](figures/TOI-6707_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-6707 b subtracted; 346,382 points over 2691.7 d, white noise 2207 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.39. Listed: 43.67704 d (3917 ppm, SNR 12.86, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.35814 d | 5070 | 0.613 | 14.23 | 6 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 10, 53.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 9.6σ (1366 and 8235 ppm): an eclipsing binary at 174.7163 d?) |
| 73.56251 d | 4864 | 0.579 | 13.94 | 9 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 70.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.3σ; odd/even depths differ by 6.7σ (1815 and 6808 ppm): an eclipsing binary at 147.1250 d?) |
| 58.80644 d | 4244 | 0.537 | 13.75 | 9 | threshold (odd/even depths differ by 14.1σ (10627 and 1274 ppm): an eclipsing binary at 117.6129 d?) |
| 70.9665 d | 4012 | 0.572 | 13.18 | 9 | threshold (odd/even depths differ by 10.0σ (1221 and 7311 ppm): an eclipsing binary at 141.9330 d?) |
| 43.67704 d | 3917 | 0.486 | 12.86 | 13 | candidate (odd/even depths differ by 12.5σ (8971 and 1127 ppm): an eclipsing binary at 87.3541 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

