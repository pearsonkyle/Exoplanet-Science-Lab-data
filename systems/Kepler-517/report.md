# Kepler-517

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138297129 | 9 | 30 min, 2 min | 148,587 | 2458683 to 2460559 |
| Kepler | kplr005966322 | 23 | 29 min, 59 s | 399,486 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 2.546 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 8.313 mmag (an upper bound).

## Kepler-517 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.77) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | 20 | 3.82 | 0.02604 +0.00026 −0.00027 | 89.45 +0.07 −0.05 | 0.588 +0.036 −0.048 | 61.43 +2.58 −2.06 | 6.368 +0.041 −0.044 | 678 +13 −14 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.77; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.8 yr; T0 2455737.510080 ± 0.000665, P 60.92824167 ± 9.6e-5 d; χ²ᵣ 1.576, scatter 4.92 min (median error 3.82 min). No flag.

No period stands out in the O − C.

Period change (not significant): -27280 ± 15200 ms/yr (ΔBIC -2.065).

![O − C of Kepler-517 b](figures/Kepler-517_b_oc.svg)

**Velocities:** no velocities.

![Kepler-517 b folded, Kepler](figures/Kepler-517_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-517 b subtracted; 148,042 points over 1875.84 d, white noise 2901 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.2633 d | 27010 | 0.673 | 14.4 | 1 |  (1 transit with data) |
| 95.09128 d | 27010 | 0.673 | 14.4 | 1 | threshold (1 transit with data) |
| 71.10903 d | 3810 | 1.63 | 8.664 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 22, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.5σ; odd/even depths differ by 11.6σ (1880 and 17037 ppm): an eclipsing binary at 142.2181 d?) |
| 91.54155 d | 3762 | 1.76 | 8.232 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 17, 10.2σ; another planet's transit or a gap's edge?)) |
| 51.62592 d | 2424 | 1.25 | 6.681 | 3 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 31, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.6σ; odd/even depths differ by 12.9σ (19952 and 1238 ppm): an eclipsing binary at 103.2518 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-517 b subtracted; 398,379 points over 1470.42 d, white noise 73.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.69668 d | 96.27 | 3.04 | 8.303 | 11 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 4, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (55 and 131 ppm): an eclipsing binary at 199.3934 d?) |
| 87.05753 d | 67.3 | 4.36 | 8.212 | 15 | threshold (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 5, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.7σ (99 and 39 ppm): an eclipsing binary at 174.1151 d?) |
| 84.26359 d | 91.38 | 2.34 | 7.933 | 15 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 5, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 62.52688 d | 88.76 | 2.12 | 7.786 | 17 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 7, 10.8σ; another planet's transit or a gap's edge?)) |
| 49.84805 d | 58.2 | 3.33 | 7.752 | 25 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 9, 13.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (93 and 32 ppm): an eclipsing binary at 99.6961 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-517 b subtracted; 546,589 points over 5605.67 d, white noise 74.53 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.11345 d | 69.51 | 4.03 | 8.444 | 19 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 5, 14.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (120 and 22 ppm): an eclipsing binary at 176.2269 d?) |
| 85.65413 d | 75.98 | 3.14 | 8.397 | 18 | threshold (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 5, 13.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (115 and 42 ppm): an eclipsing binary at 171.3083 d?) |
| 72.11242 d | 77.02 | 2.85 | 8.262 | 19 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 6, 13.4σ; another planet's transit or a gap's edge?)) |
| 83.17482 d | 96.59 | 2.01 | 8.224 | 17 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 5, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (134 and 56 ppm): an eclipsing binary at 166.3496 d?) |
| 62.62311 d | 87.1 | 2.04 | 7.926 | 21 | residue (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 7, 9.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (138 and 45 ppm): an eclipsing binary at 125.2462 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

