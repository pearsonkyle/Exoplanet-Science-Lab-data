# TOI-7333

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 160585062 | 33 | 2 min, 30 min, 10 min, 3 min | 262,400 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 32 sectors; 5-95 % range 3.196 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 8.321 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 7.308 mmag (an upper bound).

## TOI-7333 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 119 | folded (SNR 17.9) | — | 0.02736 +0.00075 −0.00078 | 89.44 +0.36 −0.46 | 0.191 +0.144 −0.122 | 19.26 +0.53 −0.68 | 2.491 +0.057 −0.046 | 749 +42 −42 | ok, 119 windows |

TESS: too shallow to time transit by transit; all 150 transits folded at one period: T0 2459670.21807 ± 0.00223, P 6.2644555 ± 0.0000245 d, 714 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 2797 m/s, mass < 20.71 M Jup (95%), e held.

![TOI-7333 b folded, TESS](figures/TOI-7333_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-7333 b subtracted; 261,195 points over 1979.44 d, white noise 2459 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Listed: 2.698706 d (338.2 ppm, SNR 11.46, 271 transits); 17.39252 d (596.6 ppm, SNR 10.21, 39 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.698706 d | 338.2 | 2.04 | 11.46 | 271 | threshold |
| 17.39252 d | 596.6 | 3.5 | 10.21 | 39 | candidate |
| 10.88545 d | 584.4 | 1.92 | 9.372 | 64 | threshold |
| 5.397437 d | 391.6 | 2.02 | 9.238 | 132 | alias |
| 1.349361 d | 190.1 | 1.84 | 8.566 | 532 | alias (odd/even depths differ by 6.6σ; odd/even depths differ by 6.7σ (42 and 341 ppm): an eclipsing binary at 2.6987 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

