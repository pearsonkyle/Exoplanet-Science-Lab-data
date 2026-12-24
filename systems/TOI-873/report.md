# TOI-873

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237920046 | 22 | 2 min | 358,602 | 2458325 to 2460988 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 22 sectors; 5-95 % range 3.116 ppt. ZTF: none (south of its sky, or too bright).

## TOI-873 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 82 | folded (SNR 16.2) | — | 0.02980 +0.00100 −0.00095 | 89.15 +0.45 −0.37 | 0.327 +0.126 −0.169 | 21.91 +0.77 −0.89 | 2.013 +0.059 −0.057 | 888 +60 −56 | ok, 82 windows |

TESS: too shallow to time transit by transit; all 112 transits folded at one period: T0 2459654.81516 ± 0.00172, P 5.9312239 ± 0.0000133 d, 877 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 1238 m/s, mass < 7.149 M Jup (95%), e held.

![TOI-873 b folded, TESS](figures/TOI-873_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-873 b subtracted; 357,034 points over 2662.95 d, white noise 3327 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.28031 d | 2655 | 2.3 | 11.66 | 5 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 36, 13.5σ; another planet's transit or a gap's edge?)) |
| 100.0035 d | 2508 | 2.08 | 11.54 | 5 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 26, 13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.3σ (565 and 2976 ppm): an eclipsing binary at 200.0070 d?) |
| 72.02956 d | 2207 | 3.14 | 11.27 | 4 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 36, 15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.7σ; odd/even depths differ by 8.8σ (617 and 4071 ppm): an eclipsing binary at 144.0591 d?) |
| 60.068 d | 1429 | 2.31 | 8.758 | 8 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 43, 16.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (2631 and 771 ppm): an eclipsing binary at 120.1360 d?) |
| 51.15603 d | 1211 | 2.68 | 8.223 | 8 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 51, 17.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.5σ (1892 and 581 ppm): an eclipsing binary at 102.3121 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

