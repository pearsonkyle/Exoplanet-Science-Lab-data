# Kepler-883

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243271051 | 13 | 30 min, 2 min | 164,116 | 2458683 to 2460559 |
| Kepler | kplr011954842 | 15 | 29 min, 59 s | 92,977 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 4.525 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-883 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 34.5) | — | 0.01609 +0.00028 −0.00029 | 87.73 +0.16 −0.16 | 0.759 +0.027 −0.029 | 19.12 +0.82 −0.67 | 3.494 +0.092 −0.080 | 259 +9 −9 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 88 transits folded at one period: T0 2455686.95232 ± 0.003, P 12.9849418 ± 0.0000918 d, 222 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 7388 m/s, mass < 94.16 M Jup (95%), e held.

![Kepler-883 b folded, Kepler](figures/Kepler-883_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-883 b subtracted; 163,264 points over 1875.84 d, white noise 4540 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.04977 d | 6302 | 2.53 | 11.91 | 3 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 83.2; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (5268 and 9450 ppm): an eclipsing binary at 192.0995 d?) |
| 91.72445 d | 6337 | 4.96 | 11.07 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 3, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (3804 and 7989 ppm): an eclipsing binary at 183.4489 d?) |
| 85.61557 d | 7584 | 2.23 | 10.93 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 3, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.3σ; odd/even depths differ by 12.3σ (22596 and 2694 ppm): an eclipsing binary at 171.2311 d?) |
| 94.54145 d | 3521 | 6.93 | 9.701 | 2 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 0, 4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.5σ (2147 and 6440 ppm): an eclipsing binary at 189.0829 d?) |
| 90.53722 d | 3719 | 6.38 | 9.589 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 8.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-883 b subtracted; 92,713 points over 1470.42 d, white noise 126.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.59097 d | 122.1 | 3 | 7.369 | 13 | candidate |
| 93.98554 d | 104.5 | 3.48 | 6.346 | 11 | candidate |
| 83.2776 d | 126.3 | 1.75 | 5.805 | 12 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 13, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ) |
| 2.711047 d | 32.8 | 0.62 | 4.855 | 11 | alias (one transit deviates (epoch 288, -4.0σ; another planet's transit or a gap's edge?)) |
| 20.67142 d | 39.66 | 3.14 | 4.777 | 47 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-883 b subtracted; 256,010 points over 5605.67 d, white noise 138.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.47414 d | 97.76 | 3.04 | 5.931 | 18 | alias |
| 94.08678 d | 155.2 | 1.31 | 5.321 | 6 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 11, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ (240 and 38 ppm): an eclipsing binary at 188.1736 d?) |
| 49.57857 d | 67.83 | 2.94 | 5.185 | 24 | candidate (single event: one transit carries 55% of the SNR²) |
| 44.09855 d | 77.33 | 2.01 | 5.179 | 32 | candidate |
| 95.17747 d | 110 | 2.22 | 4.703 | 15 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 11, 5.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

