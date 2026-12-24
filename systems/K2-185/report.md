# K2-185

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 337607207 | 5 | 2 min, 3 min | 64,209 | 2459500 to 2461062 |
| K2 | ktwo211611158 | 3 | 29 min, 59 s | 189,241 | 2457140 to 2458302 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 2.692 ppt. ZTF g: no period in 7 seasons, rms beyond its errors 5.735 mmag (an upper bound).

## K2-185 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 5.1) | — | — | — | — | — | — | — | not run |
| K2 | 20 | folded (SNR 13.3) | — | 0.01318 +0.00058 −0.00057 | 88.17 +0.18 −0.16 | 0.713 +0.037 −0.052 | 22.39 +0.90 −0.80 | 2.615 +0.124 −0.112 | 174 +16 −15 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.1; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 22 transits folded at one period: T0 2457718.02029 ± 0.00212, P 10.6162449 ± 0.0000672 d, 175 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (K2; one stellar density, 1.885 +0.246 −0.202 g/cm³, every a/R★ from it): Rp/R★ 0.00935 +0.00150 −0.00120, i 87.88 +0.26 −0.21°, b 0.830 +0.066 −0.094, a/R★ 22.40 +0.93 −0.83.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 1749 m/s, mass < 18.6 M Jup (95%), e held.

![K2-185 b folded, K2](figures/K2-185_b_k2_fold.svg)

## K2-185 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 6.72) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 5 | 3.96 | 0.02525 +0.00044 −0.00049 | 89.41 +0.05 −0.05 | 0.673 +0.032 −0.036 | 65.15 +2.59 −2.44 | 4.772 +0.087 −0.076 | 637 +22 −25 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 3.0 yr; T0 2457739.007367 ± 0.002220, P 52.71386094 ± 2.2e-4 d; χ²ᵣ 2.91, scatter 10.1 min (median error 3.96 min). No flag.

![O − C of K2-185 c](figures/K2-185_c_oc.svg)

**All 2 planets of the star in one fit** (K2; one stellar density, 1.885 +0.246 −0.202 g/cm³, every a/R★ from it): Rp/R★ 0.02524 +0.00045 −0.00047, i 89.41 +0.05 −0.05°, b 0.673 +0.032 −0.038, a/R★ 65.18 +2.71 −2.42.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 1655 m/s, mass < 29.96 M Jup (95%), e held.

![K2-185 c folded, K2](figures/K2-185_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-185 b, K2-185 c subtracted; 63,973 points over 1561.92 d, white noise 2660 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 11.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.43295 d | 2523 | 2.87 | 10.73 | 2 | untested (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 26, 4.1σ; another planet's transit or a gap's edge?)) |
| 54.25917 d | 2523 | 2.87 | 10.73 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 28, 4.1σ; another planet's transit or a gap's edge?)) |
| 52.38816 d | 2523 | 2.87 | 10.73 | 2 | residue (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 29, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.2σ (4172 and 1183 ppm): an eclipsing binary at 104.7763 d?) |
| 50.64189 d | 2523 | 2.87 | 10.73 | 2 | unstable (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 30, 4.1σ; another planet's transit or a gap's edge?)) |
| 49.00828 d | 2523 | 2.87 | 10.73 | 2 | unstable (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 31, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.2σ (4172 and 1183 ppm): an eclipsing binary at 98.0166 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-185 b, K2-185 c subtracted; 188,531 points over 1162.73 d, white noise 351 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 14.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.62338 d | 5747 | 1.77 | 95.62 | 1 | alias (1 transit with data; odd/even depths differ by 45.3σ (141 and 5738 ppm): an eclipsing binary at 137.2468 d?) |
| 94.80375 d | 5723 | 1.68 | 94.4 | 1 | alias (1 transit with data; odd/even depths differ by 49.9σ (123 and 5786 ppm): an eclipsing binary at 189.6075 d?) |
| 67.71377 d | 4724 | 1.63 | 85.29 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -35.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 39.5σ; odd/even depths differ by 50.1σ (5808 and 455 ppm): an eclipsing binary at 135.4275 d?; odd/even transits offset by 19.8 min (3.4σ): an eccentric eclipsing binary at 135.4275 d?) |
| 97.77196 d | 3813 | 1.84 | 78.51 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -44.2σ; another planet's transit or a gap's edge?)) |
| 48.92394 d | 2811 | 1.72 | 66.42 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 20, 49.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 68.4σ; odd/even depths differ by 71.2σ (301 and 5780 ppm): an eclipsing binary at 97.8479 d?) |

![Periodogram, K2](figures/residual_k2.svg)

**TESS + K2:** K2-185 b, K2-185 c subtracted; 252,504 points over 3922.67 d, white noise 2475 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 22.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.62146 d | 5634 | 1.92 | 134.8 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 72.2σ (123 and 5673 ppm): an eclipsing binary at 137.2429 d?) |
| 97.81887 d | 5635 | 1.84 | 134.1 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -13.5σ; another planet's transit or a gap's edge?)) |
| 94.82522 d | 5719 | 1.82 | 133.3 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.0σ; odd/even depths differ by 69.0σ (123 and 5700 ppm): an eclipsing binary at 189.6504 d?) |
| 67.71357 d | 4631 | 1.63 | 119.2 | 4 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 1122.0; odd/even depths differ by 56.7σ; odd/even depths differ by 58.5σ (5757 and 602 ppm): an eclipsing binary at 135.4271 d?; odd/even transits offset by 13.9 min (3.8σ): an eccentric eclipsing binary at 135.4271 d?) |
| 46.13641 d | 2797 | 1.53 | 90.1 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 22, 64.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 41.9σ (103 and 2866 ppm): an eclipsing binary at 92.2728 d?) |

![Periodogram, TESS + K2](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

