# TOI-4561

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 33716474 | 32 | 2 min | 512,169 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 32 sectors; 5-95 % range 1.535 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4561 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | folded (SNR 11.6) | — | 0.01986 +0.00118 −0.00102 | 87.78 +0.20 −0.20 | 0.809 +0.036 −0.045 | 20.83 +1.09 −0.95 | 2.039 +0.144 −0.144 | 395 +48 −39 | ok, 73 windows |

TESS: too shallow to time transit by transit; all 109 transits folded at one period: T0 2459688.27234 ± 0.00188, P 8.9355551 ± 0.0000214 d, 329 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 679.2 m/s, mass < 6.874 M Jup (95%), e held.

![TOI-4561 b folded, TESS](figures/TOI-4561_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4561 b subtracted; 509,916 points over 2720.53 d, white noise 1689 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.05892 d | 697.8 | 1.4 | 6.138 | 7 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 23, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1311 and 430 ppm): an eclipsing binary at 154.1178 d?) |
| 33.63046 d | 248.6 | 3.33 | 5.979 | 21 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 53, 6.8σ; another planet's transit or a gap's edge?)) |
| 90.24941 d | 319.3 | 3.79 | 5.653 | 10 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 19, 5.5σ; another planet's transit or a gap's edge?)) |
| 59.44181 d | 395.5 | 1.99 | 5.137 | 11 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 30, 5.4σ; another planet's transit or a gap's edge?)) |
| 41.57247 d | 438.6 | 1.11 | 4.919 | 14 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

