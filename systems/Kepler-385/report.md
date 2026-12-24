# Kepler-385

Built 2026-12-23 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27082352 | 4 | 2 min | 64,672 | 2460368 to 2460584 |
| Kepler | kplr011968463 | 22 | 29 min, 59 s | 568,037 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 29.09 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-385 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 22.2) | — | 0.01843 +0.00046 −0.00051 | 89.37 +0.41 −0.52 | 0.185 +0.140 −0.122 | 16.58 +0.52 −0.57 | 4.598 +0.126 −0.115 | 340 +17 −18 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 115 transits folded at one period: T0 2455809.33709 ± 0.00389, P 10.0436994 ± 0.000109 d, 331 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.704 +0.086 −0.067 g/cm³, every a/R★ from it): Rp/R★ 0.01919 +0.00116 −0.00105, i 89.29 +0.48 −0.63°, b 0.192 +0.171 −0.128, a/R★ 15.54 +0.61 −0.51.

**Velocities:** no velocities.

![Kepler-385 b folded, Kepler](figures/Kepler-385_b_kepler_fold.svg)

## Kepler-385 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 19.6) | — | 0.01823 +0.00051 −0.00051 | 89.61 +0.27 −0.37 | 0.146 +0.136 −0.100 | 21.34 +0.69 −0.66 | 5.429 +0.148 −0.153 | 332 +19 −18 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455811.39615 ± 0.00484, P 15.1619424 ± 0.000205 d, 332 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 23 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.704 +0.086 −0.067 g/cm³, every a/R★ from it): Rp/R★ 0.01858 +0.00083 −0.00083, i 89.66 +0.24 −0.38°, b 0.123 +0.135 −0.086, a/R★ 20.45 +0.80 −0.67.

**Velocities:** no velocities.

![Kepler-385 c folded, Kepler](figures/Kepler-385_c_kepler_fold.svg)

## Kepler-385 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.43) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | folded (SNR 10.3) | — | 0.01766 +0.00099 −0.00096 | 89.50 +0.19 −0.15 | 0.473 +0.109 −0.168 | 54.48 +3.06 −3.10 | 7.141 +0.283 −0.347 | 312 +36 −33 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455785.93907 ± 0.00745, P 56.4149231 ± 0.00117 d, 294 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 0.704 +0.086 −0.067 g/cm³, every a/R★ from it): Rp/R★ 0.01894 +0.00145 −0.00152, i 89.25 +0.14 −0.11°, b 0.648 +0.077 −0.112, a/R★ 49.10 +1.93 −1.60.

**Velocities:** no velocities.

![Kepler-385 d folded, Kepler](figures/Kepler-385_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-385 b, Kepler-385 c, Kepler-385 d subtracted; 64,318 points over 216.64 d, white noise 43830 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.80585 d | 17900 | 5.18 | 6.384 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?)) |
| 14.59107 d | 6586 | 6.18 | 5.803 | 7 | unstable (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 1, 6.3σ; another planet's transit or a gap's edge?)) |
| 45.72685 d | 19520 | 1.75 | 5.612 | 3 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (8995 and 30803 ppm): an eclipsing binary at 91.4537 d?) |
| 49.36778 d | 21790 | 2.87 | 5.476 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 11.47735 d | 4577 | 7.56 | 5.374 | 9 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 1, 6.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-385 b, Kepler-385 c, Kepler-385 d subtracted; 566,736 points over 1238.55 d, white noise 441.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Listed: 0.6467437 d (92.58 ppm, SNR 11.44, 630 transits); 6.063255 d (148.6 ppm, SNR 10.67, 172 transits); 27.90481 d (232.2 ppm, SNR 10.35, 40 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6467437 d | 92.58 | 1.01 | 11.44 | 630 | threshold |
| 6.063255 d | 148.6 | 3.18 | 10.67 | 172 | threshold |
| 27.90481 d | 232.2 | 5.31 | 10.35 | 40 | threshold |
| 1.293486 d | 113.7 | 0.954 | 9.63 | 284 | alias |
| 0.9701226 d | 83.66 | 1.03 | 8.528 | 446 | threshold (odd/even depths differ by 3.0σ (55 and 114 ppm): an eclipsing binary at 1.9402 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-385 b, Kepler-385 c, Kepler-385 d subtracted; 631,065 points over 5398.92 d, white noise 455.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.71. Listed: 0.6467427 d (101 ppm, SNR 11.79, 706 transits); 6.063214 d (150.6 ppm, SNR 10.77, 187 transits); 27.90359 d (233.6 ppm, SNR 10.4, 44 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6467427 d | 101 | 0.904 | 11.79 | 706 | threshold |
| 6.063214 d | 150.6 | 3.18 | 10.77 | 187 | threshold |
| 27.90359 d | 233.6 | 5.31 | 10.4 | 44 | threshold |
| 1.293495 d | 101.8 | 1.22 | 9.736 | 604 | alias |
| 12.12605 d | 134.7 | 4.71 | 8.45 | 97 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

