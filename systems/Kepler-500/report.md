# Kepler-500

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271968263 | 4 | 2 min | 74,624 | 2460313 to 2460559 |
| Kepler | kplr008041216 | 18 | 29 min, 59 s | 227,617 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 13.11 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 3.19 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-500 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 2.19) | — | — | — | — | — | — | — | not run |
| Kepler | 142 | 136 | 8.57 | 0.02419 +0.00033 −0.00032 | 87.92 +0.31 −0.27 | 0.572 +0.050 −0.063 | 15.75 +0.72 −0.64 | 3.510 +0.043 −0.042 | 585 +16 −16 | ok, 136 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.19; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 136 times over 4.0 yr; T0 2455690.993661 ± 0.000552, P 8.50833551 ± 1.1e-5 d; χ²ᵣ 1.286, scatter 10.39 min (median error 8.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): 555.3 ± 1780 ms/yr (ΔBIC 4.788).

![O − C of Kepler-500 b](figures/Kepler-500_b_oc.svg)

**Transits and velocities in one fit** (10 velocities: Gaia RVS, 10): the sets are too coarse for this planet: K < 50160 m/s, mass < 713.8 M Jup (95%), e held.

![Kepler-500 b folded, Kepler](figures/Kepler-500_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-500 b subtracted; 74,325 points over 246.347 d, white noise 13680 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.29493 d | 7355 | 6.34 | 9.175 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 3, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (10930 and 4176 ppm): an eclipsing binary at 130.5899 d?) |
| 64.08162 d | 7860 | 5.37 | 9.052 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 3, 2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (11430 and 4445 ppm): an eclipsing binary at 128.1632 d?) |
| 63.04394 d | 8208 | 4.54 | 8.717 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 3, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (11816 and 4712 ppm): an eclipsing binary at 126.0879 d?) |
| 88.67999 d | 6662 | 6.34 | 8.311 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 2, 3.7σ; another planet's transit or a gap's edge?)) |
| 59.11832 d | 6660 | 6.34 | 8.308 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.1σ (10930 and 2704 ppm): an eclipsing binary at 118.2366 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-500 b subtracted; 227,058 points over 1459.45 d, white noise 187.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6652762 d | 38.99 | 0.287 | 6.128 | 175 | alias |
| 11.89062 d | 51.87 | 2.83 | 6.095 | 105 | alias |
| 3.366125 d | 46.07 | 1.01 | 6.03 | 60 | alias |
| 5.950208 d | 49.61 | 1.33 | 5.652 | 153 | alias |
| 3.631729 d | 55.13 | 0.659 | 5.617 | 32 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-500 b subtracted; 301,446 points over 5594.7 d, white noise 187.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.94986 d | 187.1 | 1.82 | 6.035 | 15 | alias |
| 55.85893 d | 115.3 | 3.06 | 5.995 | 21 | alias |
| 67.88861 d | 81.41 | 5.05 | 5.524 | 21 | alias |
| 76.96895 d | 89.5 | 5.28 | 5.41 | 16 | alias |
| 86.29775 d | 90.99 | 5.96 | 5.392 | 15 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

