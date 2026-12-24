# TOI-4600

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 232608943 | 38 | 30 min, 2 min | 428,396 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 38 sectors; 5-95 % range 2.626 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 2.769 mmag (an upper bound).

## TOI-4600 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 9 | 4.05 | 0.07846 +0.00087 −0.00084 | 89.72 +0.03 −0.03 | 0.584 +0.035 −0.042 | 95.36 +3.17 −2.91 | 7.718 +0.084 −0.078 | 6156 +138 −131 | ok, 9 windows |

**All missions on one line:** 9 times over 5.2 yr; T0 2459832.845835 ± 0.005310, P 82.68986260 ± 7.4e-4 d; χ²ᵣ 31.29, scatter 21.51 min (median error 4.05 min). Flags: excess scatter.

Period change (not significant): 197300 ± 75200 ms/yr (ΔBIC -213.2).

![O − C of TOI-4600 b](figures/TOI-4600_b_oc.svg)

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.069 +0.061 −0.069 g/cm³, every a/R★ from it): Rp/R★ 0.07505 +0.00070 −0.00077, i 89.95 +0.04 −0.05°, b 0.082 +0.079 −0.057, a/R★ 90.77 +0.88 −1.02.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 1272 m/s, mass < 25.31 M Jup (95%), e held.

![TOI-4600 b folded, TESS](figures/TOI-4600_b_tess_fold.svg)

## TOI-4600 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 5.6 | 0.10662 +0.00191 −0.00183 | 89.93 +0.03 −0.03 | 0.317 +0.100 −0.151 | 307.66 +10.12 −11.66 | 11.000 +0.129 −0.125 | 11369 +410 −387 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**All 2 planets of the star in one fit** (TESS; one stellar density, 2.069 +0.061 −0.069 g/cm³, every a/R★ from it): Rp/R★ 0.11178 +0.00100 −0.00100, i 89.88 +0.00 −0.00°, b 0.628 +0.012 −0.013, a/R★ 294.33 +2.84 −3.31.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 876.3 m/s, mass < 32.99 M Jup (95%), e held.

![TOI-4600 c folded, TESS](figures/TOI-4600_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-4600 b, TOI-4600 c subtracted; 426,299 points over 1979.4 d, white noise 2692 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.30291 d | 771.7 | 1.95 | 6.027 | 11 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 17, 7.1σ; another planet's transit or a gap's edge?)) |
| 99.20867 d | 835.6 | 1.8 | 5.979 | 10 | unstable (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 11, 6.6σ; another planet's transit or a gap's edge?)) |
| 35.34424 d | 443.5 | 2.34 | 5.955 | 26 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 31, 7.2σ; another planet's transit or a gap's edge?)) |
| 55.01145 d | 644.5 | 1.94 | 5.935 | 15 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 20, 7.5σ; another planet's transit or a gap's edge?)) |
| 87.51405 d | 694.3 | 2.46 | 5.917 | 10 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 12, 7.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

