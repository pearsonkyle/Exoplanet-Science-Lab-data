# Kepler-212

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158551888 | 10 | 30 min, 10 min, 2 min | 86,406 | 2458683 to 2460533 |
| Kepler | kplr007515212 | 18 | 29 min, 59 s | 235,613 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 14.27 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-212 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.46) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 7.9) | — | 0.00615 +0.00033 −0.00031 | 89.45 +0.39 −0.46 | 0.185 +0.146 −0.133 | 19.32 +0.64 −0.65 | 6.316 +0.236 −0.270 | 38 +4 −4 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455687.99763 ± 0.00869, P 16.2582375 ± 0.000335 d, 32.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.543 +0.036 −0.046 g/cm³, every a/R★ from it): Rp/R★ 0.00672 +0.00056 −0.00059, i 89.09 +0.61 −0.63°, b 0.310 +0.215 −0.209, a/R★ 19.65 +0.43 −0.57.

**Transits and velocities in one fit** (47 velocities: Gaia RVS, 47): the sets are too coarse for this planet: K < 3450 m/s, mass < 48.9 M Jup (95%), e held.

![Kepler-212 b folded, Kepler](figures/Kepler-212_b_kepler_fold.svg)

## Kepler-212 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 37 | folded (SNR 46.5) | — | 0.01550 +0.00019 −0.00022 | 89.69 +0.21 −0.24 | 0.167 +0.122 −0.110 | 30.45 +0.45 −0.81 | 7.980 +0.072 −0.082 | 240 +6 −7 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455691.15309 ± 0.00704, P 31.8048027 ± 0.000531 d, 232 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 0.543 +0.036 −0.046 g/cm³, every a/R★ from it): Rp/R★ 0.01571 +0.00028 −0.00031, i 89.66 +0.22 −0.25°, b 0.186 +0.123 −0.118, a/R★ 30.73 +0.67 −0.89.

**Transits and velocities in one fit** (47 velocities: Gaia RVS, 47): the sets are too coarse for this planet: K < 3512 m/s, mass < 62.32 M Jup (95%), e held.

![Kepler-212 c folded, Kepler](figures/Kepler-212_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-212 b, Kepler-212 c subtracted; 85,726 points over 1849.77 d, white noise 8654 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.63289 d | 419500 | 0.432 | 39.49 | 0 |  (0 transits with data) |
| 83.54331 d | 8849 | 7.02 | 13.27 | 4 | alias (inconsistent depths: χ²/dof 19.8; odd/even depths differ by 3.9σ; odd/even depths differ by 3.2σ (9797 and 2841 ppm): an eclipsing binary at 167.0866 d?) |
| 55.70588 d | 6263 | 9.74 | 13.14 | 6 | alias (inconsistent depths: χ²/dof 12.9; odd/even depths differ by 3.3σ; odd/even depths differ by 3.7σ (5247 and 8990 ppm): an eclipsing binary at 111.4118 d?; odd/even transits offset by 109.5 min (5.5σ): an eccentric eclipsing binary at 111.4118 d?) |
| 71.61463 d | 7781 | 9.74 | 12.89 | 3 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 15, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (16531 and 6321 ppm): an eclipsing binary at 143.2293 d?) |
| 41.76343 d | 4314 | 9.02 | 12.2 | 9 | alias (inconsistent depths: χ²/dof 15.4; odd/even depths differ by 7.7σ; odd/even depths differ by 7.5σ (7494 and 2129 ppm): an eclipsing binary at 83.5269 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-212 b, Kepler-212 c subtracted; 234,681 points over 1459.46 d, white noise 108 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.83841 d | 116 | 1.68 | 6.328 | 16 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 20, 12.0σ; another planet's transit or a gap's edge?)) |
| 62.10781 d | 62.64 | 3.31 | 5.196 | 20 | alias |
| 85.33893 d | 80.88 | 2.28 | 4.878 | 13 | candidate |
| 60.13671 d | 42.38 | 5.92 | 4.852 | 17 | candidate |
| 26.55645 d | 55.96 | 1.42 | 4.764 | 39 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 54, 11.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-212 b, Kepler-212 c subtracted; 320,668 points over 5568.59 d, white noise 112.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 35.01657 d | 73.39 | 1.63 | 5.492 | 40 | alias |
| 65.46858 d | 38.27 | 5.5 | 3.962 | 20 |  (one transit deviates (epoch 14, 4.8σ; another planet's transit or a gap's edge?)) |
| 30.56487 d | 42.46 | 1.96 | 3.753 | 47 |  (one transit deviates (epoch 29, 2.8σ; another planet's transit or a gap's edge?)) |
| 40.21437 d | 30.49 | 4.68 | 3.654 | 38 |  (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 36, 9.9σ; another planet's transit or a gap's edge?)) |
| 46.10528 d | 48.96 | 2.21 | 3.613 | 30 |  |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

