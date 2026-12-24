# TOI-269

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 220479565 | 21 | 2 min | 343,645 | 2458386 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 21 sectors; 5-95 % range 3.455 ppt. ZTF: none (south of its sky, or too bright).

## TOI-269 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 132 | folded (SNR 59.4) | — | 0.06893 +0.00087 −0.00079 | 87.63 +0.12 −0.11 | 0.822 +0.013 −0.014 | 19.91 +0.65 −0.63 | 0.970 +0.015 −0.013 | 4751 +120 −108 | ok, 132 windows |

TESS: too shallow to time transit by transit; all 170 transits folded at one period: T0 2459716.72007 ± 0.000744, P 3.6977108 ± 0.00000359 d, 4420 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (14 velocities: HARPS post-2015, 14; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 665.9 m/s, mass < 1.983 M Jup (95%), e 0.710 +0.198 −0.211, ω 84.2 +77.6 −253.4°. The catalogue: K 7.6 m/s, 0.0276879 M Jup, e 0.425.

![TOI-269 b folded, TESS](figures/TOI-269_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-269 b subtracted; 342,172 points over 2659.9 d, white noise 3648 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.32272 d | 9764 | 1.31 | 25.81 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 37, 26.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.6σ; odd/even depths differ by 16.7σ (14314 and 857 ppm): an eclipsing binary at 138.6454 d?) |
| 53.16209 d | 6811 | 1.3 | 20.78 | 6 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 48, 31.0σ; another planet's transit or a gap's edge?)) |
| 82.31383 d | 15970 | 0.447 | 20.45 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, -12.6σ; another planet's transit or a gap's edge?)) |
| 73.46265 d | 5288 | 1.33 | 19.83 | 6 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 35, 33.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 23.5σ; odd/even depths differ by 23.5σ (13646 and 619 ppm): an eclipsing binary at 146.9253 d?) |
| 53.77221 d | 5264 | 1.3 | 19.4 | 7 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 48, 33.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.7σ; odd/even depths differ by 9.7σ (1595 and 7242 ppm): an eclipsing binary at 107.5444 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

