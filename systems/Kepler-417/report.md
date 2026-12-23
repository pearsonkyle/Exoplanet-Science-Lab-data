# Kepler-417

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270705374 | 4 | 2 min | 73,460 | 2460313 to 2460559 |
| Kepler | kplr007207061 | 22 | 29 min, 59 s | 568,040 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 47.26 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 4.971 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-417 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 1.76) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 24.5) | — | 0.02727 +0.00072 −0.00071 | 89.10 +0.36 −0.27 | 0.447 +0.098 −0.161 | 28.48 +1.88 −1.65 | 3.060 +0.046 −0.046 | 744 +40 −38 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455799.18723 ± 0.00265, P 12.3308917 ± 0.0000915 d, 698 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 28 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.001 +0.439 −0.499 g/cm³, every a/R★ from it): Rp/R★ 0.02727 +0.00093 −0.00084, i 89.21 +0.32 −0.28°, b 0.398 +0.112 −0.155, a/R★ 28.89 +1.35 −1.70.

**Velocities:** no velocities.

![Kepler-417 b folded, Kepler](figures/Kepler-417_b_kepler_fold.svg)

## Kepler-417 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 28.2) | — | 0.02923 +0.00083 −0.00073 | 89.41 +0.36 −0.28 | 0.353 +0.135 −0.208 | 33.83 +1.56 −2.15 | 3.487 +0.079 −0.095 | 854 +49 −42 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455808.34130 ± 0.00303, P 15.9425264 ± 0.000135 d, 835 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 23 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 3.001 +0.439 −0.499 g/cm³, every a/R★ from it): Rp/R★ 0.02829 +0.00090 −0.00093, i 89.50 +0.33 −0.31°, b 0.302 +0.155 −0.195, a/R★ 34.29 +1.60 −2.02.

**Velocities:** no velocities.

![Kepler-417 c folded, Kepler](figures/Kepler-417_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-417 b, Kepler-417 c subtracted; 73,101 points over 246.344 d, white noise 49500 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.663809 d | 9308 | 2.44 | 5.734 | 17 | candidate |
| 2.143439 d | 11780 | 0.531 | 5.711 | 50 | candidate |
| 1.922506 d | 10700 | 0.535 | 5.251 | 51 | candidate |
| 2.872277 d | 9670 | 0.92 | 5.227 | 36 | candidate |
| 4.981271 d | 14780 | 0.703 | 5.217 | 20 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-417 b, Kepler-417 c subtracted; 566,694 points over 1238.55 d, white noise 645.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.16323 d | 526 | 2.6 | 6.526 | 12 | residue (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 13, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (878 and 278 ppm): an eclipsing binary at 164.3265 d?) |
| 93.6835 d | 526.9 | 2.41 | 6.033 | 11 | residue (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 11, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.6σ (923 and 282 ppm): an eclipsing binary at 187.3670 d?) |
| 0.6207506 d | 97.26 | 0.385 | 5.472 | 588 | alias |
| 4.263196 d | 220.7 | 0.483 | 5.291 | 84 | candidate |
| 2.387852 d | 140.1 | 0.651 | 5.217 | 151 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-417 b, Kepler-417 c subtracted; 640,069 points over 5373.79 d, white noise 664.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.28702 d | 580.9 | 2.46 | 6.538 | 11 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 11, 7.7σ; another planet's transit or a gap's edge?)) |
| 82.16348 d | 534.5 | 2.51 | 6.449 | 13 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 13, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (913 and 280 ppm): an eclipsing binary at 164.3270 d?) |
| 93.68314 d | 563.5 | 2.21 | 6.18 | 13 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 11, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (955 and 295 ppm): an eclipsing binary at 187.3663 d?) |
| 48.5382 d | 523.5 | 1.38 | 6.113 | 18 | candidate |
| 60.744 d | 371.6 | 3.25 | 6.091 | 20 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 18, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (104 and 614 ppm): an eclipsing binary at 121.4880 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

