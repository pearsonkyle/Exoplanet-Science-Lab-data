# TOI-2084

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 441738827 | 37 | 30 min, 2 min, 10 min | 505,279 | 2458711 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 33 sectors; 5-95 % range 7.054 ppt. ZTF g: no period in 26 seasons, rms beyond its errors 17.49 mmag (an upper bound). ZTF r: 39.36 d in 1 of 26 seasons (not reliable), rms beyond its errors 12.07 mmag (an upper bound).

## TOI-2084 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 135 | folded (SNR 21.5) | — | 0.04765 +0.00121 −0.00110 | 89.43 +0.35 −0.38 | 0.230 +0.141 −0.140 | 23.18 +0.63 −0.91 | 2.041 +0.040 −0.037 | 2271 +116 −103 | ok, 134 windows |

TESS: too shallow to time transit by transit; all 170 transits folded at one period: T0 2459689.31246 ± 0.00176, P 6.0784872 ± 0.000019 d, 2120 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (22 velocities: Gaia RVS, 22): the sets are too coarse for this planet: K < 9780 m/s, mass < 56.39 M Jup (95%), e held.

![TOI-2084 b folded, TESS](figures/TOI-2084_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2084 b, TOI-2084.02 subtracted; 502,863 points over 1951.4 d, white noise 7330 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.45. Listed: 76.01767 d (25810 ppm, SNR 24.99, 7 transits); 67.19454 d (24440 ppm, SNR 24.43, 9 transits); 87.38024 d (20090 ppm, SNR 17.52, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.82928 d | 29500 | 0.24 | 26.99 | 7 | alias (odd/even depths differ by 19.6σ (43687 and 3206 ppm): an eclipsing binary at 153.6586 d?) |
| 79.04175 d | 24500 | 0.242 | 25.83 | 6 | alias (odd/even depths differ by 13.8σ (35502 and 8491 ppm): an eclipsing binary at 158.0835 d?) |
| 76.01767 d | 25810 | 0.239 | 24.99 | 7 | threshold (odd/even depths differ by 16.1σ (40715 and 3992 ppm): an eclipsing binary at 152.0353 d?) |
| 67.19454 d | 24440 | 0.229 | 24.43 | 9 | candidate (odd/even depths differ by 20.1σ (43556 and 3317 ppm): an eclipsing binary at 134.3891 d?) |
| 92.72915 d | 20060 | 0.255 | 22.52 | 9 | alias (odd/even depths differ by 14.6σ (31126 and 4852 ppm): an eclipsing binary at 185.4583 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

