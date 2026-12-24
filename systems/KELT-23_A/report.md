# KELT-23 A

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 458478250 | 19 | 2 min | 273,364 | 2458683 to 2460610 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 19 sectors; 5-95 % range 1.245 ppt. ZTF: none (south of its sky, or too bright).

## KELT-23 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 170 | 169 | 0.253 | 0.13306 +0.00025 −0.00027 | 85.99 +0.06 −0.06 | 0.530 +0.006 −0.007 | 7.59 +0.03 −0.03 | 2.287 +0.003 −0.003 | 17706 +66 −71 | ok, 85 windows |

TESS fit: 85 of 169 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 169 times over 5.3 yr; T0 2459624.366290 ± 0.000014, P 2.25528768 ± 4.8e-8 d; χ²ᵣ 0.8419, scatter 0.2361 min (median error 0.253 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5.168 ± 5.6 ms/yr (ΔBIC 4.28).

![O − C of KELT-23 A b](figures/KELT-23_A_b_oc.svg)

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 586.6 m/s, mass < 3.766 M Jup (95%), e held. The catalogue: K 150.6 m/s, 0.938 M Jup, e 0.

**Long baseline:** 180 times over 6.749 yr (literature 11, TESS 169): dP/dt 6.274 ± 5.79 ms/yr (ΔBIC 4.021). No flag; Q′★ above 1.5e+4 (95%) if the planet raises the tide.

![All published times of KELT-23 A b](figures/KELT-23_A_b_baseline.svg)

![KELT-23 A b folded, TESS](figures/KELT-23_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-23 A b subtracted; 272,083 points over 1926.94 d, white noise 893.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Listed: 100.0169 d (1741 ppm, SNR 16.18, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.82682 d | 1877 | 1.58 | 16.62 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 11.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ) |
| 100.0169 d | 1741 | 1.72 | 16.18 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.9σ; odd/even depths differ by 14.0σ (3266 and 246 ppm): an eclipsing binary at 200.0338 d?) |
| 57.82525 d | 1502 | 1.27 | 14.42 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, 15.1σ; another planet's transit or a gap's edge?)) |
| 43.41516 d | 1377 | 1.38 | 13.93 | 5 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 25, 14.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 7.6σ (1894 and 284 ppm): an eclipsing binary at 86.8303 d?) |
| 46.66585 d | 1226 | 1.26 | 13.24 | 4 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 23, 16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 7.2σ (1689 and 149 ppm): an eclipsing binary at 93.3317 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

