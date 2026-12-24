# Kepler-161

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159444082 | 5 | 2 min | 87,305 | 2460313 to 2460559 |
| Kepler | kplr007440748 | 18 | 29 min, 59 s | 168,596 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 10.54 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 3.609 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-161 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 249 | folded (SNR 72.2) | — | 0.02624 +0.00037 −0.00044 | 87.38 +0.19 −0.19 | 0.682 +0.027 −0.029 | 14.93 +0.51 −0.47 | 1.933 +0.036 −0.035 | 688 +20 −23 | ok, 248 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 274 transits folded at one period: T0 2455696.28933 ± 0.00171, P 4.9213559 ± 0.0000199 d, 619 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.569 +0.242 −0.244 g/cm³, every a/R★ from it): Rp/R★ 0.02585 +0.00050 −0.00051, i 87.42 +0.19 −0.20°, b 0.670 +0.032 −0.033, a/R★ 14.87 +0.45 −0.49.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 24920 m/s, mass < 216 M Jup (95%), e held.

![Kepler-161 b folded, Kepler](figures/Kepler-161_b_kepler_fold.svg)

## Kepler-161 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 4.3) | — | — | — | — | — | — | — | not run |
| Kepler | 176 | folded (SNR 45.8) | — | 0.02848 +0.00070 −0.00076 | 87.32 +0.13 −0.13 | 0.880 +0.013 −0.016 | 18.87 +0.62 −0.66 | 1.529 +0.044 −0.051 | 811 +41 −42 | ok, 172 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.3; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 193 transits folded at one period: T0 2455695.99871 ± 0.00114, P 7.0642966 ± 0.0000192 d, 590 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.569 +0.242 −0.244 g/cm³, every a/R★ from it): Rp/R★ 0.02860 +0.00071 −0.00067, i 87.34 +0.11 −0.11°, b 0.877 +0.011 −0.011, a/R★ 18.92 +0.58 −0.62.

**Transits and velocities in one fit** (15 velocities: Gaia RVS, 15): the sets are too coarse for this planet: K < 22760 m/s, mass < 223.9 M Jup (95%), e held.

![Kepler-161 c folded, Kepler](figures/Kepler-161_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-161 b, Kepler-161 c subtracted; 86,808 points over 246.343 d, white noise 11340 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.15565 d | 5454 | 0.991 | 6.45 | 9 | candidate |
| 27.32717 d | 13540 | 0.405 | 5.676 | 4 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, 12.0σ; another planet's transit or a gap's edge?)) |
| 1.599316 d | 2540 | 0.373 | 5.315 | 75 | candidate |
| 14.65241 d | 5232 | 1.03 | 4.783 | 6 | candidate |
| 21.57327 d | 4806 | 1.17 | 4.751 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-161 b, Kepler-161 c subtracted; 167,960 points over 1459.46 d, white noise 207.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.1634 d | 210.2 | 2.34 | 7.812 | 21 | alias (inconsistent depths: χ²/dof 4.9) |
| 9.273787 d | 82.9 | 2.16 | 7.565 | 132 | alias (inconsistent depths: χ²/dof 1.6) |
| 3.631956 d | 39.11 | 3.44 | 6.972 | 342 | alias (inconsistent depths: χ²/dof 1.7) |
| 5.663348 d | 47.15 | 3.67 | 6.898 | 219 | alias (inconsistent depths: χ²/dof 1.7) |
| 4.630916 d | 50.06 | 2.22 | 6.518 | 261 | unstable (inconsistent depths: χ²/dof 2.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-161 b, Kepler-161 c subtracted; 254,840 points over 5594.69 d, white noise 210 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.46192 d | 236.4 | 2.78 | 8.374 | 16 | alias (inconsistent depths: χ²/dof 5.2; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (132 and 305 ppm): an eclipsing binary at 192.9238 d?) |
| 29.77992 d | 106.4 | 3.76 | 7.972 | 48 | threshold (one transit deviates (epoch 46, 5.1σ; another planet's transit or a gap's edge?)) |
| 33.31146 d | 151.3 | 1.46 | 6.594 | 43 | alias (one transit deviates (epoch 3, 5.7σ; another planet's transit or a gap's edge?)) |
| 63.26506 d | 182.8 | 1.81 | 6.576 | 22 | alias (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 2, 6.4σ; another planet's transit or a gap's edge?)) |
| 37.53875 d | 99.44 | 4.08 | 6.531 | 35 | candidate (inconsistent depths: χ²/dof 3.5) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

