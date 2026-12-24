# TOI-4030

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 390021939 | 40 | 30 min, 10 min, 2 min | 400,143 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 26 sectors; 5-95 % range 6.853 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound).

## TOI-4030 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 354 | folded (SNR 49.2) | — | 0.05336 +0.00104 −0.00100 | 88.83 +0.85 −0.99 | 0.156 +0.125 −0.113 | 7.56 +0.15 −0.19 | 2.642 +0.041 −0.049 | 2848 +112 −106 | ok, 177 windows |

TESS: too shallow to time transit by transit; all 429 transits folded at one period: T0 2459673.96117 ± 0.00225, P 2.5089892 ± 0.0000099 d, 2870 ppm in the fold.

TESS fit: 177 of 354 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 14300 m/s, mass < 97.07 M Jup (95%), e held.

![TOI-4030 b folded, TESS](figures/TOI-4030_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4030 b subtracted; 397,970 points over 1979.42 d, white noise 6518 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.45114 d | 14930 | 0.677 | 22.93 | 7 | candidate (odd/even depths differ by 15.3σ (23219 and 2931 ppm): an eclipsing binary at 164.9023 d?) |
| 64.76701 d | 14640 | 0.644 | 22.13 | 7 | threshold (odd/even depths differ by 26.9σ (39269 and 1964 ppm): an eclipsing binary at 129.5340 d?) |
| 55.48465 d | 11380 | 0.782 | 20.66 | 9 | alias (odd/even depths differ by 23.3σ (1302 and 27402 ppm): an eclipsing binary at 110.9693 d?) |
| 76.42167 d | 12000 | 0.717 | 20.37 | 10 | threshold (odd/even depths differ by 14.5σ (18580 and 1028 ppm): an eclipsing binary at 152.8433 d?) |
| 98.8379 d | 3978 | 8.5 | 18.44 | 9 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 56.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.6σ; odd/even depths differ by 13.5σ (6374 and 613 ppm): an eclipsing binary at 197.6758 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

