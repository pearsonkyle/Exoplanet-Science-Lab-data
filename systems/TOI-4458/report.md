# TOI-4458

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229671380 | 41 | 30 min, 2 min, 10 min, 3 min | 430,511 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 41 sectors; 5-95 % range 1.727 ppt. ZTF: none (south of its sky, or too bright).

## TOI-4458 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 231 | 229 | 3.17 | 0.05989 +0.00036 −0.00028 | 88.65 +0.90 −1.14 | 0.137 +0.112 −0.091 | 5.64 +0.05 −0.11 | 5.811 +0.019 −0.019 | 3587 +44 −34 | ok, not converged, 77 windows |

TESS fit: 77 of 229 windows fitted (one in 3), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 229 times over 5.4 yr; T0 2459892.876701 ± 0.000146, P 3.93937943 ± 1.0e-6 d; χ²ᵣ 1.061, scatter 3.754 min (median error 3.17 min). No flag.

No period stands out in the O − C.

Period change (not significant): 85.21 ± 110 ms/yr (ΔBIC 4.794).

![O − C of TOI-4458 b](figures/TOI-4458_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 1431 m/s, mass < 14.59 M Jup (95%), e held. The catalogue: K 173 m/s, 1.737 M Jup, e 0.03.

![TOI-4458 b folded, TESS](figures/TOI-4458_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4458 b subtracted; 428,254 points over 1979.15 d, white noise 1671 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.939385 d | 114.9 | 8.26 | 12.23 | 231 | residue (inconsistent depths: χ²/dof 2.8) |
| 1.969783 d | 75.71 | 6.75 | 10.15 | 462 | residue (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 5.6σ; odd/even depths differ by 5.3σ (119 and 41 ppm): an eclipsing binary at 3.9396 d?) |
| 7.87866 d | 123.1 | 8.31 | 9.315 | 115 | residue (inconsistent depths: χ²/dof 2.8) |
| 11.81835 d | 156.3 | 7.76 | 9.188 | 75 | residue (inconsistent depths: χ²/dof 2.1) |
| 5.909307 d | 103.5 | 8.23 | 8.873 | 153 | residue (inconsistent depths: χ²/dof 2.2; odd/even depths differ by 3.5σ; odd/even depths differ by 3.2σ (147 and 74 ppm): an eclipsing binary at 11.8186 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

