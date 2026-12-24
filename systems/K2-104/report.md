# K2-104

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175194958 | 4 | 2 min | 62,020 | 2459500 to 2460286 |
| K2 | ktwo211969807 | 3 | 29 min, 59 s | 189,820 | 2457140 to 2458302 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 19.8 ppt. ZTF g: 12.45 d in 2 of 7 seasons (not reliable), rms beyond its errors 15.25 mmag (an upper bound). ZTF r: 17.93 d in 2 of 9 seasons, rms beyond its errors 9.858 mmag (an upper bound). Rotation period: **17.93 d** (ZTF r).

## K2-104 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 2.26) | — | — | — | — | — | — | — | not run |
| K2 | 100 | folded (SNR 31.1) | — | 0.03317 +0.00091 −0.00091 | 88.12 +0.87 −0.66 | 0.352 +0.103 −0.156 | 10.72 +0.45 −0.43 | 1.366 +0.025 −0.024 | 1100 +61 −59 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.26; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 106 transits folded at one period: T0 2457720.79446 ± 0.00127, P 1.9742059 ± 0.00000745 d, 1360 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![K2-104 b folded, K2](figures/K2-104_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-104 b subtracted; 61,816 points over 785.18 d, white noise 21460 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 4.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.684885 d | 4569 | 0.895 | 5.779 | 31 | candidate |
| 1.045639 d | 7192 | 0.125 | 5.636 | 85 | candidate |
| 1.312434 d | 4618 | 0.399 | 5.631 | 64 | alias |
| 0.5484652 d | 3637 | 0.234 | 5.28 | 155 | candidate |
| 2.099149 d | 4043 | 0.653 | 5.059 | 40 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-104 b subtracted; 189,092 points over 1162.73 d, white noise 2435 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.78832 d | 37790 | 1.35 | 88.86 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 57.1σ (555 and 38052 ppm): an eclipsing binary at 189.5766 d?) |
| 68.62802 d | 37560 | 1.56 | 88.67 | 1 | threshold (1 transit with data; odd/even depths differ by 47.6σ (985 and 37568 ppm): an eclipsing binary at 137.2560 d?) |
| 97.74805 d | 39860 | 0.957 | 83.48 | 1 | alias (1 transit with data) |
| 67.71497 d | 29010 | 1.11 | 76.27 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, -37.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 43.7σ; odd/even depths differ by 60.9σ (39311 and 1857 ppm): an eclipsing binary at 135.4299 d?; odd/even transits offset by 32.1 min (3.2σ): an eccentric eclipsing binary at 135.4299 d?) |
| 46.13632 d | 19560 | 0.992 | 59.08 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -38.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

**TESS + K2:** K2-104 b subtracted; 250,908 points over 3145.91 d, white noise 19300 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.62941 d | 37540 | 1.56 | 112.2 | 1 | threshold (1 transit with data; odd/even depths differ by 58.9σ (974 and 37572 ppm): an eclipsing binary at 137.2588 d?) |
| 97.84926 d | 37540 | 1.48 | 111.9 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -7.3σ; another planet's transit or a gap's edge?)) |
| 94.82129 d | 37800 | 1.48 | 111.7 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -8.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ) |
| 67.73186 d | 26280 | 1.03 | 87.94 | 4 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 1053.9; odd/even depths differ by 54.6σ; odd/even depths differ by 57.5σ (39022 and 2834 ppm): an eclipsing binary at 135.4637 d?) |
| 46.13797 d | 20170 | 0.905 | 71.98 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 1581.3; odd/even depths differ by 8.0σ; odd/even depths differ by 26.7σ (356 and 20599 ppm): an eclipsing binary at 92.2759 d?) |

![Periodogram, TESS + K2](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

