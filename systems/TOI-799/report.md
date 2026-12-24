# TOI-799

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 255685030 | 22 | 30 min, 2 min, 3 min | 330,984 | 2458354 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 21 sectors; 5-95 % range 1.751 ppt. ZTF: none (south of its sky, or too bright).

## TOI-799 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 86 | folded (SNR 16.5) | — | 0.01846 +0.00064 −0.00066 | 87.51 +0.33 −0.35 | 0.641 +0.052 −0.057 | 14.76 +0.75 −0.81 | 2.275 +0.051 −0.053 | 341 +24 −24 | ok, 87 windows |

TESS: too shallow to time transit by transit; all 119 transits folded at one period: T0 2459698.25333 ± 0.00202, P 5.5451661 ± 0.0000144 d, 349 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 624 m/s, mass < 5.817 M Jup (95%), e held.

![TOI-799 b folded, TESS](figures/TOI-799_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-799 b subtracted; 329,301 points over 2691.7 d, white noise 1327 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.88288 d | 1198 | 2.99 | 15.23 | 5 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 19, 29.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.1σ (1763 and 477 ppm): an eclipsing binary at 165.7658 d?) |
| 87.10701 d | 1361 | 2.67 | 14.56 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 28.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.6σ; odd/even depths differ by 15.6σ (169 and 3154 ppm): an eclipsing binary at 174.2140 d?) |
| 96.47938 d | 1171 | 3 | 14.28 | 5 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 17, 29.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.6σ; odd/even depths differ by 11.8σ (2097 and 165 ppm): an eclipsing binary at 192.9588 d?) |
| 83.75673 d | 972.7 | 3 | 12.75 | 5 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 30.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 8.1σ (1330 and -145 ppm): an eclipsing binary at 167.5135 d?) |
| 90.28358 d | 789.1 | 2.49 | 11.59 | 8 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, 30.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.4σ (243 and 1139 ppm): an eclipsing binary at 180.5672 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

