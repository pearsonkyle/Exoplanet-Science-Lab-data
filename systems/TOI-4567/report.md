# TOI-4567

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 307849973 | 15 | 30 min, 2 min | 231,660 | 2458438 to 2460933 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 15 sectors; 5-95 % range 2.916 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4567 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 13.1) | — | 0.03623 +0.00141 −0.00138 | 89.41 +0.11 −0.10 | 0.508 +0.071 −0.076 | 49.26 +1.90 −1.73 | 3.300 +0.071 −0.095 | 1313 +104 −98 | ok, 15 windows |

TESS: too shallow to time transit by transit; all 24 transits folded at one period: T0 2459678.61523 ± 0.00267, P 23.5424831 ± 0.0000873 d, 1270 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 836.1 m/s, mass < 8.416 M Jup (95%), e held.

![TOI-4567 b folded, TESS](figures/TOI-4567_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4567 b, TOI-4567.01 subtracted; 230,644 points over 2494.99 d, white noise 2996 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.12447 d | 1155 | 2.7 | 7.988 | 7 | alias (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 11.1; odd/even depths differ by 5.1σ; odd/even depths differ by 4.9σ (366 and 1791 ppm): an eclipsing binary at 108.2489 d?) |
| 51.91915 d | 1396 | 1.77 | 7.565 | 7 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 48, 4.0σ; another planet's transit or a gap's edge?)) |
| 72.17437 d | 1029 | 2.98 | 7.307 | 7 | alias (inconsistent depths: χ²/dof 12.6) |
| 55.11222 d | 895.8 | 2.95 | 6.227 | 7 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 28, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (255 and 1363 ppm): an eclipsing binary at 110.2244 d?) |
| 99.39125 d | 1382 | 2.84 | 6.22 | 4 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 17, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (1973 and 338 ppm): an eclipsing binary at 198.7825 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

