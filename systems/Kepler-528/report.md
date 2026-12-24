# Kepler-528

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271877680 | 8 | 30 min, 2 min, 3 min | 100,028 | 2458683 to 2460367 |
| Kepler | kplr010545066 | 15 | 29 min, 59 s | 171,855 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 15.21 ppt. ZTF g: no period in 2 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 22.42 d in 1 of 3 seasons (not reliable), rms beyond its errors 4.313 mmag (an upper bound).

## Kepler-528 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | folded (SNR 31.1) | — | 0.01696 +0.00037 −0.00038 | 89.47 +0.36 −0.45 | 0.257 +0.185 −0.171 | 27.76 +0.95 −1.93 | 5.350 +0.088 −0.093 | 288 +13 −13 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 58 transits folded at one period: T0 2455703.12848 ± 0.00486, P 19.7829379 ± 0.000228 d, 268 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (9 velocities: Gaia RVS, 9): the sets are too coarse for this planet: K < 14050 m/s, mass < 211.7 M Jup (95%), e held.

![Kepler-528 b folded, Kepler](figures/Kepler-528_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-528 b subtracted; 99,713 points over 1684.07 d, white noise 15570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.06553 d | 22670 | 6.6 | 8.399 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 75.1621 d | 22910 | 6.62 | 8.205 | 2 | candidate (single event: one transit carries 82% of the SNR²) |
| 95.80224 d | 32490 | 3.68 | 7.711 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 85.7178 d | 32470 | 3.68 | 7.708 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 41.13709 d | 16890 | 2.22 | 7.312 | 4 | candidate (single event: one transit carries 54% of the SNR²; odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (34440 and 13959 ppm): an eclipsing binary at 82.2742 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-528 b subtracted; 171,421 points over 1459.45 d, white noise 177 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.79326 d | 115.5 | 4.06 | 6.382 | 16 | alias (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 20, 5.6σ; another planet's transit or a gap's edge?)) |
| 86.09551 d | 209.1 | 1.77 | 5.875 | 10 | alias (inconsistent depths: χ²/dof 5.4) |
| 98.60383 d | 123.9 | 4.83 | 5.693 | 9 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 12, 5.9σ; another planet's transit or a gap's edge?)) |
| 38.85957 d | 105.5 | 1.77 | 4.758 | 25 | alias (single event: one transit carries 51% of the SNR²) |
| 30.68737 d | 121.7 | 0.969 | 4.715 | 3 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-528 b subtracted; 271,173 points over 5402.93 d, white noise 182.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.08415 d | 63.26 | 4.55 | 5.018 | 36 | candidate |
| 31.95517 d | 104.9 | 1.65 | 4.8 | 37 | alias |
| 41.01424 d | 111.8 | 1.8 | 4.629 | 29 | alias (single event: one transit carries 52% of the SNR²) |
| 20.50251 d | 45.36 | 3.81 | 4.146 | 58 | alias (inconsistent depths: χ²/dof 2.2) |
| 23.53797 d | 29.7 | 9.35 | 4.034 | 51 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

