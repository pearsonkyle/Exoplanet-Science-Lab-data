# TOI-2184

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 176956893 | 40 | 30 min, 2 min | 483,265 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 29 sectors; 5-95 % range 1.902 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2184 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 139 | 112 | 8.23 | 0.04223 +0.00050 −0.00042 | 84.36 +0.68 −0.75 | 0.579 +0.048 −0.051 | 6.31 +0.24 −0.27 | 6.844 +0.053 −0.049 | 1784 +42 −35 | ok, 56 windows |

TESS fit: 56 of 112 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 112 times over 7.4 yr; T0 2460010.476712 ± 0.000519, P 6.90679407 ± 4.6e-6 d; χ²ᵣ 0.9536, scatter 10.27 min (median error 8.23 min). No flag.

No period stands out in the O − C.

Period change (not significant): -160.8 ± 444 ms/yr (ΔBIC 4.587).

![O − C of TOI-2184 b](figures/TOI-2184_b_oc.svg)

**Transits and velocities in one fit** (77 velocities: Gaia RVS, 77): the sets are too coarse for this planet: K < 611.6 m/s, mass < 7.427 M Jup (95%), e held. The catalogue: K 53.4 m/s, 0.65 M Jup, e 0.08.

![TOI-2184 b folded, TESS](figures/TOI-2184_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2184 b subtracted; 480,988 points over 2720.51 d, white noise 2014 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.4346 d | 437.3 | 13.5 | 9.079 | 8 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 17.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.2σ; odd/even depths differ by 8.2σ (72 and 858 ppm): an eclipsing binary at 196.8692 d?) |
| 73.16697 d | 444.2 | 6.69 | 8.878 | 14 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 30.6) |
| 81.35798 d | 310.9 | 11.7 | 7.919 | 12 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 19.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.1σ (119 and 610 ppm): an eclipsing binary at 162.7160 d?) |
| 40.67926 d | 182.8 | 13.5 | 6.793 | 22 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 20.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (71 and 282 ppm): an eclipsing binary at 81.3585 d?) |
| 61.71734 d | 283.8 | 9.44 | 6.735 | 14 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, 17.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

