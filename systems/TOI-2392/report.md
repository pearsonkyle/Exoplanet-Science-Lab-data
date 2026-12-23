# TOI-2392

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 149349867 | 38 | 30 min, 2 min, 3 min | 451,248 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 37 sectors; 5-95 % range 1.154 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2392 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 104 | folded (SNR 11.8) | — | 0.01108 +0.00059 −0.00059 | 87.82 +0.99 −0.79 | 0.446 +0.126 −0.193 | 11.63 +0.66 −0.69 | 5.462 +0.236 −0.244 | 123 +13 −13 | ok, 104 windows |

TESS: too shallow to time transit by transit; all 127 transits folded at one period: T0 2459689.66193 ± 0.0049, P 9.1694808 ± 0.0000572 d, 143 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 784.8 m/s, mass < 9.315 M Jup (95%), e held.

![TOI-2392 b folded, TESS](figures/TOI-2392_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2392 b, TOI-2392.01, TOI-2392.02 subtracted; 449,029 points over 2720.49 d, white noise 1203 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.06516 d | 821.6 | 4.8 | 14.2 | 6 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 26, 21.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.1σ; odd/even depths differ by 11.9σ (224 and 1626 ppm): an eclipsing binary at 190.1303 d?) |
| 66.10336 d | 373.1 | 5.99 | 11.26 | 12 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 38, 25.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.9σ; odd/even depths differ by 12.8σ (35 and 906 ppm): an eclipsing binary at 132.2067 d?) |
| 68.22777 d | 284.7 | 8.54 | 11.1 | 12 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 37, 26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.5σ (443 and 107 ppm): an eclipsing binary at 136.4555 d?) |
| 74.80244 d | 334.8 | 6.88 | 11.02 | 13 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 64.3; odd/even depths differ by 4.9σ; odd/even depths differ by 5.0σ (90 and 423 ppm): an eclipsing binary at 149.6049 d?) |
| 54.21721 d | 335.6 | 5.77 | 10.79 | 13 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 47, 25.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.5σ; odd/even depths differ by 9.3σ (677 and 94 ppm): an eclipsing binary at 108.4344 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

