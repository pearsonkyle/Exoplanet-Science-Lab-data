# TOI-4582

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219854519 | 42 | 30 min, 2 min, 3 min | 461,852 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 29 sectors; 5-95 % range 1.267 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4582 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | 23 | 6.62 | 0.03960 +0.00030 −0.00029 | 89.61 +0.27 −0.39 | 0.088 +0.086 −0.061 | 17.45 +0.11 −0.18 | 12.122 +0.053 −0.049 | 1568 +24 −23 | ok, 23 windows |

**All missions on one line:** 23 times over 3.4 yr; T0 2460046.659259 ± 0.000893, P 31.03437427 ± 6.8e-5 d; χ²ᵣ 0.8517, scatter 7.677 min (median error 6.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): -10210 ± 14700 ms/yr (ΔBIC 2.655).

![O − C of TOI-4582 b](figures/TOI-4582_b_oc.svg)

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 803.7 m/s, mass < 12.72 M Jup (95%), e held. The catalogue: K 31 m/s, 0.53 M Jup, e 0.51.

![TOI-4582 b folded, TESS](figures/TOI-4582_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4582 b subtracted; 459,517 points over 1979.42 d, white noise 1280 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Listed: 81.44977 d (1406 ppm, SNR 14.74, 8 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.54747 d | 1610 | 0.959 | 15.39 | 6 | alias (odd/even depths differ by 9.8σ (689 and 2734 ppm): an eclipsing binary at 199.0949 d?) |
| 94.64163 d | 1794 | 0.942 | 14.95 | 5 | alias (odd/even depths differ by 14.0σ (274 and 3611 ppm): an eclipsing binary at 189.2833 d?) |
| 81.44977 d | 1406 | 1.45 | 14.74 | 8 | candidate (odd/even depths differ by 14.9σ (362 and 3338 ppm): an eclipsing binary at 162.8995 d?) |
| 89.55627 d | 1512 | 0.925 | 13.54 | 6 | candidate (odd/even depths differ by 10.1σ (377 and 2669 ppm): an eclipsing binary at 179.1125 d?) |
| 54.14673 d | 1017 | 0.782 | 12.31 | 14 | candidate (odd/even depths differ by 8.8σ (360 and 1808 ppm): an eclipsing binary at 108.2935 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

