# Kepler-141

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273681580 | 10 | 30 min, 2 min, 3 min | 136,810 | 2458683 to 2460559 |
| Kepler | kplr010552611 | 16 | 29 min, 59 s | 206,258 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 6.297 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 6 seasons, rms beyond its errors 8.075 mmag (an upper bound).

## Kepler-141 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 81 | not recovered (fold SNR 3.19) | — | — | — | — | — | — | — | not run |
| Kepler | 294 | folded (SNR 11.7) | — | 0.00745 +0.00030 −0.00033 | 89.18 +0.58 −0.84 | 0.153 +0.151 −0.107 | 10.62 +0.30 −0.31 | 2.208 +0.071 −0.073 | 56 +5 −5 | ok, 294 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.19; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 319 transits folded at one period: T0 2455689.71353 ± 0.00206, P 3.1076392 ± 0.0000151 d, 52.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.273 +0.122 −0.130 g/cm³, every a/R★ from it): Rp/R★ 0.00837 +0.00067 −0.00064, i 88.10 +1.08 −0.85°, b 0.350 +0.154 −0.201, a/R★ 10.51 +0.18 −0.20.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 7147 m/s, mass < 48.71 M Jup (95%), e held.

![Kepler-141 b folded, Kepler](figures/Kepler-141_b_kepler_fold.svg)

## Kepler-141 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | not recovered (fold SNR 3.01) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 42.3) | — | 0.01600 +0.00028 −0.00026 | 89.60 +0.28 −0.32 | 0.128 +0.098 −0.088 | 18.13 +0.28 −0.32 | 2.969 +0.039 −0.037 | 256 +9 −8 | ok, 125 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 144 transits folded at one period: T0 2455687.60548 ± 0.00259, P 7.0106384 ± 0.0000428 d, 263 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.273 +0.122 −0.130 g/cm³, every a/R★ from it): Rp/R★ 0.01637 +0.00034 −0.00034, i 89.63 +0.26 −0.36°, b 0.116 +0.111 −0.081, a/R★ 18.08 +0.32 −0.35.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 2825 m/s, mass < 24.73 M Jup (95%), e held.

![Kepler-141 c folded, Kepler](figures/Kepler-141_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-141 b, Kepler-141 c subtracted; 136,200 points over 1875.84 d, white noise 5680 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6075724 d | 507 | 1.28 | 8.271 | 375 | threshold |
| 0.8100934 d | 568.2 | 1.19 | 7.741 | 273 | threshold |
| 84.82252 d | 5027 | 2.99 | 7.155 | 2 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.2σ (3908 and 16508 ppm): an eclipsing binary at 169.6450 d?) |
| 68.86464 d | 4441 | 3.28 | 7.007 | 2 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?)) |
| 82.97996 d | 4671 | 2.99 | 6.928 | 2 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-141 b, Kepler-141 c subtracted; 205,628 points over 1470.43 d, white noise 144.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.99502 d | 155.7 | 1.74 | 6.359 | 14 | candidate |
| 65.36173 d | 85.73 | 4.35 | 5.882 | 14 | alias (one transit deviates (epoch 2, 3.6σ; another planet's transit or a gap's edge?)) |
| 61.86049 d | 75.39 | 4.28 | 5.322 | 16 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 2, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (38 and 128 ppm): an eclipsing binary at 123.7210 d?) |
| 67.2759 d | 122.5 | 2.02 | 5.273 | 13 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 21, 5.8σ; another planet's transit or a gap's edge?)) |
| 77.18969 d | 79.57 | 4.6 | 5.141 | 12 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-141 b, Kepler-141 c subtracted; 341,904 points over 5605.67 d, white noise 152.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.36017 d | 83.8 | 4.36 | 5.846 | 16 | alias (one transit deviates (epoch 2, 3.5σ; another planet's transit or a gap's edge?)) |
| 41.11629 d | 112.5 | 1.4 | 5.746 | 28 | candidate |
| 44.53579 d | 84.82 | 2.69 | 5.636 | 30 | alias |
| 45.28338 d | 73.77 | 3.55 | 5.551 | 24 | alias (one transit deviates (epoch 3, 4.6σ; another planet's transit or a gap's edge?)) |
| 64.69088 d | 118.4 | 1.92 | 5.345 | 21 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

