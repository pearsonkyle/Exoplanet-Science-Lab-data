# TOI-2567

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258920431 | 41 | 30 min, 2 min | 453,024 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 41 sectors; 5-95 % range 2.577 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## TOI-2567 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 152 | 148 | 5.54 | 0.05901 +0.00063 −0.00059 | 88.04 +1.09 −0.81 | 0.295 +0.105 −0.160 | 8.61 +0.29 −0.34 | 5.420 +0.037 −0.031 | 3482 +74 −70 | ok, 74 windows |

TESS fit: 74 of 148 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 148 times over 5.4 yr; T0 2459857.501829 ± 0.000299, P 5.98394609 ± 3.1e-6 d; χ²ᵣ 0.8332, scatter 5.898 min (median error 5.54 min). No flag.

No period stands out in the O − C.

Period change (not significant): -229.1 ± 333 ms/yr (ΔBIC 4.523).

![O − C of TOI-2567 b](figures/TOI-2567_b_oc.svg)

**Transits and velocities in one fit** (55 velocities: Gaia RVS, 55): the sets are too coarse for this planet: K < 973.6 m/s, mass < 9.579 M Jup (95%), e held. The catalogue: K 20.6 m/s, 0.201 M Jup, e 0.

![TOI-2567 b folded, TESS](figures/TOI-2567_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2567 b subtracted; 450,830 points over 1979.4 d, white noise 2549 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.17554 d | 803.3 | 8.85 | 11.42 | 8 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 11, 13.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (1393 and 452 ppm): an eclipsing binary at 184.3511 d?) |
| 69.08373 d | 530.5 | 9.49 | 10.18 | 14 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 14, 15.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 5.9σ (258 and 877 ppm): an eclipsing binary at 138.1675 d?) |
| 23.02899 d | 300.4 | 7.61 | 8.631 | 41 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 44, 15.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (180 and 469 ppm): an eclipsing binary at 46.0580 d?) |
| 77.30666 d | 384.8 | 11.6 | 8.218 | 15 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 13, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.7σ (630 and 192 ppm): an eclipsing binary at 154.6133 d?) |
| 59.65727 d | 406.3 | 9.81 | 8.031 | 15 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 17, 15.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (689 and 160 ppm): an eclipsing binary at 119.3145 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

