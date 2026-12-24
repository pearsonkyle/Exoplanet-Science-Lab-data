# Kepler-230

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377782363 | 4 | 2 min | 63,293 | 2460313 to 2460559 |
| Kepler | kplr011018648 | 16 | 29 min, 59 s | 211,932 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 23.52 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-230 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.87) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | 30 | 6.49 | 0.03827 +0.00058 −0.00057 | 89.72 +0.17 −0.14 | 0.253 +0.109 −0.154 | 51.44 +1.28 −1.89 | 4.881 +0.052 −0.047 | 1465 +45 −43 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.87; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 30 times over 3.8 yr; T0 2455810.195072 ± 0.005380, P 32.62940009 ± 4.2e-4 d; χ²ᵣ 49.41, scatter 44.09 min (median error 6.49 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1191.5 d, half-amplitude 56.14 ± 1.55 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 6.97e-12 (near the sampling: an alias is possible).

![O − C of Kepler-230 b](figures/Kepler-230_b_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.439 +0.170 −0.249 g/cm³, every a/R★ from it): Rp/R★ 0.03815 +0.00054 −0.00059, i 89.74 +0.15 −0.15°, b 0.232 +0.118 −0.136, a/R★ 51.58 +1.17 −1.82.

**Velocities:** no velocities.

![Kepler-230 b folded, Kepler](figures/Kepler-230_b_kepler_fold.svg)

## Kepler-230 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.27) | — | — | — | — | — | — | — | not run |
| Kepler | 11 | folded (SNR 12.1) | — | 0.02142 +0.00106 −0.00098 | 89.67 +0.07 −0.05 | 0.596 +0.067 −0.107 | 101.77 +4.63 −4.04 | 5.718 +0.359 −0.288 | 459 +47 −41 | ok, 11 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455669.23608 ± 0.00484, P 91.7713994 ± 0.00105 d, 426 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.439 +0.170 −0.249 g/cm³, every a/R★ from it): Rp/R★ 0.02154 +0.00102 −0.00100, i 89.67 +0.05 −0.05°, b 0.596 +0.062 −0.075, a/R★ 102.78 +2.34 −3.62.

**Velocities:** no velocities.

![Kepler-230 c folded, Kepler](figures/Kepler-230_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-230 b, Kepler-230 c subtracted; 62,932 points over 246.346 d, white noise 24030 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.1264 d | 47020 | 0.62 | 11.26 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 5, -5.1σ; another planet's transit or a gap's edge?)) |
| 19.09782 d | 36270 | 0.573 | 11.1 | 4 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 12, 6.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.3σ (17273 and 42679 ppm): an eclipsing binary at 38.1956 d?) |
| 26.22382 d | 49980 | 0.54 | 11.09 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -5.4σ; another planet's transit or a gap's edge?)) |
| 25.18253 d | 47830 | 0.579 | 11.05 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, -5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (74278 and 11777 ppm): an eclipsing binary at 50.3651 d?) |
| 16.75628 d | 49930 | 0.512 | 10.99 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 2, -5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.1σ (78284 and 13522 ppm): an eclipsing binary at 33.5126 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-230 b, Kepler-230 c subtracted; 211,295 points over 1459.46 d, white noise 357.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.52215 d | 260.4 | 0.483 | 6.367 | 13 | alias (one transit deviates (epoch 138, 8.2σ; another planet's transit or a gap's edge?)) |
| 1.79044 d | 109.7 | 0.408 | 5.879 | 66 | candidate |
| 6.598845 d | 174.1 | 0.575 | 5.751 | 18 | alias |
| 9.6754 d | 161.3 | 0.932 | 5.594 | 12 | alias |
| 4.745308 d | 124.5 | 0.735 | 5.55 | 25 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-230 b, Kepler-230 c subtracted; 274,288 points over 5594.69 d, white noise 363.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.05232 d | 344.3 | 1.28 | 5.007 | 6 | residue |
| 17.47525 d | 235.3 | 0.629 | 4.965 | 12 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 83, 6.6σ; another planet's transit or a gap's edge?)) |
| 10.4576 d | 128.8 | 1.17 | 4.82 | 53 | candidate |
| 26.99049 d | 173.2 | 1.55 | 4.583 | 36 | candidate (one transit deviates (epoch 5, 4.1σ; another planet's transit or a gap's edge?)) |
| 10.79759 d | 139.4 | 0.888 | 4.464 | 19 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

