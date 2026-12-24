# K2-270

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 293375721 | 4 | 2 min | 62,656 | 2459500 to 2460286 |
| K2 | ktwo211529065 | 3 | 29 min, 59 s | 187,783 | 2457140 to 2458302 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.433 ppt. ZTF g: no period in 7 seasons, rms beyond its errors 11.25 mmag (an upper bound). ZTF r: no period in 7 seasons, rms beyond its errors 3.569 mmag (an upper bound).

## K2-270 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| K2 | 130 | folded (SNR 14.9) | — | 0.01368 +0.00065 −0.00062 | 87.86 +1.36 −1.25 | 0.265 +0.143 −0.167 | 7.02 +0.22 −0.21 | 1.638 +0.059 −0.068 | 187 +18 −17 | ok, 128 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 135 transits folded at one period: T0 2457721.27484 ± 0.00126, P 1.5436424 ± 0.00000578 d, 252 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (K2; one stellar density, 2.864 +0.279 −0.249 g/cm³, every a/R★ from it): Rp/R★ 0.01524 +0.00152 −0.00150, i 85.99 +1.89 −1.11°, b 0.499 +0.128 −0.230, a/R★ 7.12 +0.22 −0.21.

**Transits and velocities in one fit** (42 velocities: Gaia RVS, 42): the sets are too coarse for this planet: K < 1902 m/s, mass < 9.757 M Jup (95%), e held.

![K2-270 b folded, K2](figures/K2-270_b_k2_fold.svg)

## K2-270 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 8.42) | — | 0.03512 +0.00280 −0.00318 | 89.53 +0.31 −0.52 | 0.111 +0.123 −0.075 | 13.66 +0.40 −0.48 | 2.518 +0.099 −0.084 | 1234 +205 −213 | ok, 22 windows |
| K2 | 46 | 37 | 2.67 | 0.04054 +0.00053 −0.00049 | 86.95 +0.19 −0.18 | 0.761 +0.019 −0.022 | 14.29 +0.51 −0.45 | 1.670 +0.019 −0.020 | 1643 +43 −40 | ok, 37 windows |

TESS: too shallow to time transit by transit; all 25 transits folded at one period: T0 2459892.86066 ± 0.00183, P 4.3998528 ± 0.0000356 d, 1930 ppm in the fold.

**All missions on one line:** 37 times over 3.2 yr; T0 2458000.939156 ± 0.000297, P 4.39980320 ± 3.0e-6 d; χ²ᵣ 1.675, scatter 3.926 min (median error 2.67 min). No flag.

No period stands out in the O − C.

Period change (not significant): -369.8 ± 1200 ms/yr (ΔBIC 3.453).

![O − C of K2-270 c](figures/K2-270_c_oc.svg)

**All 2 planets of the star in one fit** (K2; one stellar density, 2.864 +0.279 −0.249 g/cm³, every a/R★ from it): Rp/R★ 0.04056 +0.00061 −0.00059, i 86.98 +0.18 −0.17°, b 0.754 +0.020 −0.021, a/R★ 14.31 +0.45 −0.43.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 3176 m/s, mass < 23.42 M Jup (95%), e held.

![K2-270 c folded, TESS](figures/K2-270_c_tess_fold.svg)

![K2-270 c folded, K2](figures/K2-270_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-270 b, K2-270 c subtracted; 62,454 points over 785.169 d, white noise 6178 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.43276 d | 5295 | 1.91 | 8.353 | 2 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (3313 and 8410 ppm): an eclipsing binary at 114.8655 d?) |
| 29.92438 d | 4825 | 1.53 | 8.314 | 3 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 39.12967 d | 5391 | 1.97 | 8.265 | 2 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (3133 and 8233 ppm): an eclipsing binary at 78.2593 d?) |
| 14.45357 d | 3323 | 1.98 | 8.019 | 5 | residue (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?)) |
| 32.42768 d | 3728 | 2.17 | 7.679 | 3 | residue (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-270 b, K2-270 c subtracted; 186,716 points over 1162.73 d, white noise 699.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 36.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.71332 d | 68460 | 1.5 | 283.4 | 1 | threshold (1 transit with data; odd/even depths differ by 93.7σ (69137 and 6564 ppm): an eclipsing binary at 135.4266 d?; odd/even transits offset by 12.5 min (15.0σ): an eccentric eclipsing binary at 135.4266 d?) |
| 94.80203 d | 68890 | 1.51 | 283.3 | 1 | alias (1 transit with data; odd/even depths differ by 63.1σ (158 and 69087 ppm): an eclipsing binary at 189.6041 d?) |
| 68.62189 d | 67820 | 1.78 | 272 | 1 | alias (1 transit with data; odd/even depths differ by 147.3σ (577 and 68253 ppm): an eclipsing binary at 137.2438 d?) |
| 69.9261 d | 59030 | 1.4 | 265 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, -103.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 113.1σ; odd/even depths differ by 105.3σ (2129 and 69727 ppm): an eclipsing binary at 139.8522 d?) |
| 97.69831 d | 65890 | 1.7 | 239.3 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, -52.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 54.0σ; odd/even depths differ by 198.1σ (456 and 68275 ppm): an eclipsing binary at 195.3966 d?) |

![Periodogram, K2](figures/residual_k2.svg)

**TESS + K2:** K2-270 b, K2-270 c subtracted; 249,171 points over 3145.91 d, white noise 6078 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 71.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.81668 d | 67580 | 1.91 | 604.2 | 1 | threshold (1 transit with data; odd/even depths differ by 88.4σ (170 and 67850 ppm): an eclipsing binary at 189.6334 d?) |
| 68.62189 d | 67810 | 1.78 | 602.9 | 1 | alias (1 transit with data; odd/even depths differ by 326.6σ (576 and 68252 ppm): an eclipsing binary at 137.2438 d?) |
| 97.84904 d | 67270 | 1.78 | 599.2 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, -68.1σ; another planet's transit or a gap's edge?)) |
| 67.71257 d | 68350 | 1.39 | 589.9 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 3831.5; odd/even depths differ by 61.9σ; odd/even depths differ by 217.2σ (69157 and 5649 ppm): an eclipsing binary at 135.4251 d?) |
| 69.92584 d | 58360 | 1.4 | 543.6 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 28924.4; odd/even depths differ by 232.7σ; odd/even depths differ by 215.1σ (2128 and 69009 ppm): an eclipsing binary at 139.8517 d?) |

![Periodogram, TESS + K2](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

