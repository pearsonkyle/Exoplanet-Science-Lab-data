# EPIC 211822797

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 337632006 | 3 | 2 min | 47,942 | 2459500 to 2459579 |
| K2 | ktwo211822797 | 3 | 29 min, 59 s | 188,599 | 2457140 to 2458302 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 10.94 ppt. ZTF g: no period in 6 seasons, rms beyond its errors 12.25 mmag (an upper bound). ZTF r: 12.45 d in 1 of 7 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## EPIC 211822797 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| K2 | 10 | 8 | 6.67 | 0.03206 +0.00095 −0.00094 | 89.62 +0.21 −0.14 | 0.315 +0.102 −0.167 | 47.20 +1.62 −1.57 | 3.351 +0.074 −0.071 | 1028 +62 −59 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.1 yr; T0 2458012.322172 ± 0.045100, P 21.16905109 ± 2.4e-3 d; χ²ᵣ 901.8, scatter 129.1 min (median error 6.67 min). Flags: excess scatter.

Period change (not significant): 1430000 ± 954000 ms/yr (ΔBIC -2021).

![O − C of EPIC 211822797 b](figures/EPIC_211822797_b_oc.svg)

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 6758 m/s, mass < 71.62 M Jup (95%), e held.

![EPIC 211822797 b folded, K2](figures/EPIC_211822797_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 211822797 b subtracted; 47,799 points over 78.2998 d, white noise 10400 ppm; periods 0.5 to 39.15 d; the periodogram's noise floor is SNR 5.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.57064 d | 13810 | 5.66 | 16.18 | 1 |  (1 transit with data) |
| 14.52741 d | 6048 | 3.87 | 11.03 | 4 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 3, 9.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (9931 and 2630 ppm): an eclipsing binary at 29.0548 d?) |
| 20.08286 d | 6934 | 2.43 | 10.33 | 4 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 2, 9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (2233 and 11064 ppm): an eclipsing binary at 40.1657 d?) |
| 36.6278 d | 6288 | 5.47 | 10.27 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 1, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.6σ (10340 and 2289 ppm): an eclipsing binary at 73.2556 d?) |
| 18.72272 d | 4731 | 4.75 | 9.846 | 4 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, 10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 6.8σ (1480 and 8046 ppm): an eclipsing binary at 37.4454 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 211822797 b subtracted; 187,640 points over 1162.73 d, white noise 1395 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.65999 d | 14790 | 1.97 | 76.71 | 2 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 14, -15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.8σ; odd/even depths differ by 19.2σ (17389 and 9968 ppm): an eclipsing binary at 147.3200 d?; odd/even transits offset by 25.7 min (27.5σ): an eccentric eclipsing binary at 147.3200 d?) |
| 76.05417 d | 17120 | 2.25 | 74.64 | 1 | alias (1 transit with data) |
| 82.73229 d | 17330 | 1.95 | 73.98 | 1 | alias (1 transit with data) |
| 84.96417 d | 11780 | 1.48 | 59.16 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 13, -21.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 32.6σ (15699 and 1 ppm): an eclipsing binary at 169.9283 d?) |
| 81.22626 d | 10590 | 1.44 | 55.19 | 1 | alias (1 transit with data; odd/even depths differ by 49.5σ (17997 and 172 ppm): an eclipsing binary at 162.4525 d?) |

![Periodogram, K2](figures/residual_k2.svg)

**TESS + K2:** EPIC 211822797 b subtracted; 234,945 points over 2439.03 d, white noise 9802 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.6639 d | 14900 | 1.88 | 95.53 | 3 | threshold (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 298.4; odd/even depths differ by 21.6σ; odd/even depths differ by 22.4σ (17302 and 10362 ppm): an eclipsing binary at 147.3278 d?; odd/even transits offset by 32.5 min (44.2σ): an eccentric eclipsing binary at 147.3278 d?) |
| 75.736 d | 17530 | 1.89 | 94.52 | 1 | alias (1 transit with data) |
| 82.73235 d | 17190 | 1.95 | 94.18 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 28, -10.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.9σ; odd/even depths differ by 10.9σ (17421 and -303 ppm): an eclipsing binary at 165.4647 d?) |
| 81.23938 d | 12850 | 1.45 | 75.53 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 266.1; odd/even depths differ by 56.3σ (17320 and 424 ppm): an eclipsing binary at 162.4788 d?) |
| 84.96358 d | 11810 | 1.48 | 73.42 | 3 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 438.2; odd/even depths differ by 8.6σ; odd/even depths differ by 40.4σ (15704 and 40 ppm): an eclipsing binary at 169.9272 d?) |

![Periodogram, TESS + K2](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

