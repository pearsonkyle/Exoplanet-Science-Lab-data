# TOI-481

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 339672028 | 27 | 30 min, 2 min | 432,298 | 2458386 to 2460988 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 27 sectors; 5-95 % range 0.8014 ppt. ZTF: none (south of its sky, or too bright).

## TOI-481 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | 59 | 1.03 | 0.06221 +0.00027 −0.00021 | 89.01 +0.47 −0.40 | 0.188 +0.071 −0.088 | 12.62 +0.16 −0.19 | 5.684 +0.012 −0.010 | 3870 +33 −26 | ok, not converged, 59 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 59 times over 6.9 yr; T0 2459865.023325 ± 0.000098, P 10.33116123 ± 1.2e-6 d; χ²ᵣ 1.043, scatter 1.142 min (median error 1.03 min). No flag.

No period stands out in the O − C.

Period change (not significant): 122.6 ± 115 ms/yr (ΔBIC 2.889).

![O − C of TOI-481 b](figures/TOI-481_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 20; CORALIE14 CORALIE · DRS 3.3.12, 9): the sets are too coarse for this planet: K < 476.5 m/s, mass < 5.534 M Jup (95%), e held. The catalogue: K 130.3 m/s, 1.53 M Jup, e 0.153.

![TOI-481 b folded, TESS](figures/TOI-481_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-481 b subtracted; 430,402 points over 2602.27 d, white noise 724.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.85778 d | 178.1 | 4.28 | 6.691 | 10 | alias (inconsistent depths: χ²/dof 7.2) |
| 91.62197 d | 190.3 | 3.68 | 6.54 | 9 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 19, 5.9σ; another planet's transit or a gap's edge?)) |
| 33.03191 d | 178.1 | 2.31 | 6.296 | 16 | alias (inconsistent depths: χ²/dof 5.3) |
| 59.86478 d | 174.8 | 2.82 | 5.834 | 11 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 41, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (282 and 56 ppm): an eclipsing binary at 119.7296 d?) |
| 63.75698 d | 194.1 | 3.13 | 5.399 | 7 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 39, 4.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

