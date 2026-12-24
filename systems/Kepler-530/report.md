# Kepler-530

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48305629 | 12 | 30 min, 10 min, 2 min | 100,305 | 2458683 to 2460559 |
| Kepler | kplr011015108 | 19 | 29 min, 59 s | 229,420 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 5.171 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-530 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | 32 | 4.24 | 0.03054 +0.00025 −0.00023 | 89.85 +0.11 −0.12 | 0.135 +0.108 −0.098 | 53.09 +0.53 −1.06 | 5.774 +0.033 −0.034 | 933 +15 −14 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 32 times over 3.9 yr; T0 2455593.976638 ± 0.000797, P 39.30944383 ± 7.6e-5 d; χ²ᵣ 2.973, scatter 6.359 min (median error 4.24 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 11800 ± 12600 ms/yr (ΔBIC 0.8403).

![O − C of Kepler-530 b](figures/Kepler-530_b_oc.svg)

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 3498 m/s, mass < 59.79 M Jup (95%), e held.

![Kepler-530 b folded, Kepler](figures/Kepler-530_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-530 b subtracted; 99,712 points over 1875.84 d, white noise 4565 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.78911 d | 3328 | 2.53 | 6.693 | 4 | alias (inconsistent depths: χ²/dof 9.3) |
| 86.98046 d | 6322 | 2.31 | 6.391 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 80.28965 d | 6322 | 2.31 | 6.391 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 21.01923 d | 2206 | 0.957 | 5.714 | 13 | candidate (one transit deviates (epoch 51, 4.8σ; another planet's transit or a gap's edge?)) |
| 19.519 d | 1540 | 1.88 | 5.459 | 15 | alias (one transit deviates (epoch 55, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-530 b subtracted; 228,821 points over 1470.42 d, white noise 147.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.63008 d | 135 | 2.62 | 6.956 | 14 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 6, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 47.50569 d | 72.4 | 4.29 | 6.664 | 26 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 10, 8.4σ; another planet's transit or a gap's edge?)) |
| 11.91188 d | 76.89 | 1.01 | 6.568 | 18 | candidate |
| 45.88408 d | 89.01 | 2.73 | 6.442 | 27 | alias (one transit deviates (epoch 11, 5.9σ; another planet's transit or a gap's edge?)) |
| 22.94361 d | 44.09 | 5.04 | 6.383 | 55 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 22, 8.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-530 b subtracted; 328,605 points over 5605.67 d, white noise 150.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.0804 d | 155.5 | 1.64 | 6.663 | 21 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 6, 5.6σ; another planet's transit or a gap's edge?)) |
| 60.84139 d | 98.27 | 1.82 | 5.085 | 26 | candidate |
| 21.01756 d | 64.78 | 1.45 | 4.894 | 69 | candidate |
| 61.46559 d | 93.14 | 1.75 | 4.609 | 24 | candidate |
| 37.01399 d | 84.31 | 1.36 | 4.54 | 31 | unstable |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

