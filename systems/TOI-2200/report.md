# TOI-2200

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 142105158 | 42 | 30 min, 2 min | 499,410 | 2458325 to 2461046 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 42 sectors; 5-95 % range 3.321 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2200 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 317 | 307 | 2.87 | 0.07627 +0.00082 −0.00065 | 88.78 +0.78 −0.71 | 0.224 +0.119 −0.142 | 10.53 +0.21 −0.36 | 2.248 +0.015 −0.013 | 5817 +126 −98 | ok, 154 windows |

TESS fit: 154 of 307 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 307 times over 7.4 yr; T0 2459842.890539 ± 0.000110, P 2.93602881 ± 3.9e-7 d; χ²ᵣ 0.9875, scatter 3.641 min (median error 2.87 min). No flag.

No period stands out in the O − C.

Period change (not significant): -31.65 ± 36.5 ms/yr (ΔBIC 4.975).

![O − C of TOI-2200 b](figures/TOI-2200_b_oc.svg)

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 1448 m/s, mass < 9.064 M Jup (95%), e held.

![TOI-2200 b folded, TESS](figures/TOI-2200_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2200 b subtracted; 497,126 points over 2720.49 d, white noise 3452 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.37484 d | 902.1 | 3.32 | 6.221 | 8 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 10, 4.6σ; another planet's transit or a gap's edge?)) |
| 86.83105 d | 613.9 | 3.81 | 6.037 | 14 | alias |
| 80.101 d | 1138 | 1.34 | 5.916 | 10 | alias (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 31, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.4σ (1856 and 528 ppm): an eclipsing binary at 160.2020 d?) |
| 74.64171 d | 757.4 | 1.89 | 5.177 | 13 | alias |
| 52.43835 d | 501.8 | 2.73 | 5.095 | 20 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 15, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

