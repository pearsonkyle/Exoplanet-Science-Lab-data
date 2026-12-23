# TOI-2093

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 402898317 | 32 | 2 min | 488,894 | 2458711 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 32 sectors; 5-95 % range 1.374 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2093 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 17.9) | — | 0.02736 +0.00078 −0.00087 | 89.59 +0.05 −0.05 | 0.553 +0.053 −0.058 | 77.90 +2.93 −2.54 | 4.573 +0.101 −0.118 | 748 +43 −47 | ok, 15 windows |

TESS: too shallow to time transit by transit; all 21 transits folded at one period: T0 2459666.41362 ± 0.00386, P 53.8113220 ± 0.000369 d, 670 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 385.9 m/s, mass < 5.929 M Jup (95%), e held. The catalogue: K 3.26 m/s, 0.04971236 M Jup, e 0.

![TOI-2093 c folded, TESS](figures/TOI-2093_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2093 c subtracted; 486,701 points over 1951.42 d, white noise 1427 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.77007 d | 814.7 | 3.16 | 10.71 | 6 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 21, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.8σ (1042 and 178 ppm): an eclipsing binary at 161.5401 d?) |
| 95.06347 d | 839.5 | 2.85 | 10.61 | 6 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, 18.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.6σ; odd/even depths differ by 11.7σ (159 and 2095 ppm): an eclipsing binary at 190.1269 d?) |
| 91.32265 d | 829.3 | 3.07 | 10.51 | 5 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 18.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.2σ (86 and 1403 ppm): an eclipsing binary at 182.6453 d?) |
| 88.06127 d | 612.9 | 3.02 | 9.704 | 9 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 19.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (999 and 155 ppm): an eclipsing binary at 176.1225 d?) |
| 96.21668 d | 1017 | 1.67 | 9.516 | 5 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 17, 13.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.8σ; odd/even depths differ by 8.8σ (2187 and 270 ppm): an eclipsing binary at 192.4334 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

