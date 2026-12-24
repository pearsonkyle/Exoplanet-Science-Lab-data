# Kepler-633

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138969239 | 10 | 30 min, 2 min | 149,836 | 2458683 to 2460559 |
| Kepler | kplr005374854 | 18 | 29 min, 59 s | 265,914 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 9.881 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 10.24 mmag (an upper bound).

## Kepler-633 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | not recovered (fold SNR 3.37) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 24.6) | — | 0.01352 +0.00064 −0.00064 | 87.35 +0.99 −0.74 | 0.735 +0.080 −0.178 | 15.93 +3.30 −2.26 | 2.855 +0.099 −0.088 | 183 +18 −17 | ok, 125 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455692.64348 ± 0.00234, P 8.5034023 ± 0.0000472 d, 162 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.463 +0.032 −0.050 g/cm³, every a/R★ from it): Rp/R★ 0.01475 +0.00044 −0.00048, i 85.93 +0.14 −0.22°, b 0.859 +0.013 −0.014, a/R★ 12.09 +0.27 −0.45.

**Velocities:** no velocities.

![Kepler-633 b folded, Kepler](figures/Kepler-633_b_kepler_fold.svg)

## Kepler-633 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 3.06) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 24.2) | — | 0.01276 +0.00030 −0.00031 | 89.58 +0.29 −0.40 | 0.177 +0.153 −0.122 | 23.81 +0.57 −0.92 | 7.579 +0.128 −0.123 | 163 +8 −8 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455702.46291 ± 0.00689, P 23.7831736 ± 0.000389 d, 158 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.463 +0.032 −0.050 g/cm³, every a/R★ from it): Rp/R★ 0.01320 +0.00035 −0.00040, i 89.60 +0.28 −0.37°, b 0.169 +0.141 −0.119, a/R★ 24.01 +0.54 −0.90.

**Velocities:** no velocities.

![Kepler-633 c folded, Kepler](figures/Kepler-633_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-633 b, Kepler-633 c subtracted; 149,258 points over 1875.84 d, white noise 10570 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 23.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.47616 d | 269000 | 2.07 | 84.49 | 1 | threshold (1 transit with data) |
| 95.36845 d | 127400 | 0.656 | 50.24 | 1 | threshold (1 transit with data) |
| 84.46357 d | 109000 | 0.712 | 47.93 | 1 | threshold (1 transit with data) |
| 75.59292 d | 112500 | 0.666 | 47.67 | 1 | threshold (1 transit with data) |
| 72.5692 d | 108000 | 0.724 | 47.62 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-633 b, Kepler-633 c subtracted; 265,114 points over 1459.45 d, white noise 156 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.51848 d | 98.79 | 6.38 | 7.068 | 12 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 7, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (151 and 61 ppm): an eclipsing binary at 171.0370 d?) |
| 94.9335 d | 116.9 | 4.73 | 7.051 | 11 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 6, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.9σ (70 and 204 ppm): an eclipsing binary at 189.8670 d?) |
| 92.55458 d | 103.3 | 5.54 | 6.852 | 12 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 6, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.7σ (42 and 183 ppm): an eclipsing binary at 185.1092 d?) |
| 83.09356 d | 88.93 | 6.55 | 6.796 | 13 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 7, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.1σ (136 and 54 ppm): an eclipsing binary at 166.1871 d?) |
| 5.39391 d | 58.68 | 0.656 | 5.58 | 27 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-633 b, Kepler-633 c subtracted; 414,485 points over 5594.69 d, white noise 160.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 25.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.91027 d | 102.3 | 5.52 | 6.911 | 14 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 6, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (40 and 184 ppm): an eclipsing binary at 183.8205 d?) |
| 83.09658 d | 100.8 | 5.13 | 6.81 | 14 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 7, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (151 and 55 ppm): an eclipsing binary at 166.1932 d?) |
| 81.5649 d | 103.5 | 4.5 | 6.599 | 16 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 7, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (177 and 39 ppm): an eclipsing binary at 163.1298 d?) |
| 78.9576 d | 82.51 | 5.93 | 6.478 | 17 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 8, 10.9σ; another planet's transit or a gap's edge?)) |
| 99.69898 d | 94.22 | 5.22 | 5.619 | 12 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 6, 10.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.8σ (28 and 237 ppm): an eclipsing binary at 199.3980 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

