# TOI-2337

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 230001847 | 42 | 30 min, 2 min, 3 min | 452,485 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 6.885 d in 1 of 28 sectors (not reliable); 5-95 % range 1.964 ppt. ZTF g: no period in 2 seasons, rms beyond its errors 24.75 mmag (an upper bound).

## TOI-2337 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 327 | 168 | 15.8 | 0.03472 +0.00061 −0.00072 | 80.56 +2.27 −1.77 | 0.500 +0.069 −0.102 | 3.05 +0.14 −0.13 | 7.005 +0.089 −0.095 | 1205 +43 −50 | ok, 42 windows |

TESS fit: 42 of 168 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 168 times over 5.1 yr; T0 2460048.433415 ± 0.000958, P 2.99429347 ± 6.3e-6 d; χ²ᵣ 1.459, scatter 23.49 min (median error 15.8 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 871.4 ± 766 ms/yr (ΔBIC 3.234).

![O − C of TOI-2337 b](figures/TOI-2337_b_oc.svg)

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 706.2 m/s, mass < 6.225 M Jup (95%), e held. The catalogue: K 192.2 m/s, 1.6 M Jup, e 0.019.

![TOI-2337 b folded, TESS](figures/TOI-2337_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2337 b subtracted; 450,100 points over 1979.42 d, white noise 1966 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 182. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.57957 d | 76450 | 3.63 | 750.6 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 2547.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 867.4σ; odd/even depths differ by 870.6σ (-38 and 178776 ppm): an eclipsing binary at 193.1591 d?) |
| 75.39602 d | 67680 | 3.63 | 705.5 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 2568.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 604.8σ; odd/even depths differ by 616.5σ (-134 and 117332 ppm): an eclipsing binary at 150.7920 d?) |
| 87.19729 d | 64080 | 3.51 | 681.9 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 2586.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 596.1σ; odd/even depths differ by 595.9σ (169 and 113294 ppm): an eclipsing binary at 174.3946 d?) |
| 83.95998 d | 68510 | 3.47 | 677.3 | 9 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 2373.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 654.9σ; odd/even depths differ by 655.7σ (275 and 132946 ppm): an eclipsing binary at 167.9200 d?) |
| 72.32024 d | 61590 | 3.58 | 671.5 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 16, 2585.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 942.9σ; odd/even depths differ by 943.6σ (169 and 183609 ppm): an eclipsing binary at 144.6405 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

