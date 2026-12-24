# Kepler-398

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137155210 | 9 | 30 min, 2 min | 148,782 | 2458683 to 2460559 |
| Kepler | kplr005185897 | 17 | 29 min, 59 s | 93,045 | 2454954 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 4.598 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 7.63 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 3.283 mmag (an upper bound).

## Kepler-398 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | not recovered (fold SNR 3.63) | — | — | — | — | — | — | — | not run |
| Kepler | 310 | folded (SNR 34.5) | — | 0.01144 +0.00030 −0.00025 | 89.21 +0.54 −0.56 | 0.195 +0.129 −0.134 | 14.11 +0.36 −0.36 | 2.180 +0.054 −0.053 | 131 +7 −6 | ok, 306 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 336 transits folded at one period: T0 2455685.18940 ± 0.00179, P 4.0814138 ± 0.0000173 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.240 +0.219 −0.235 g/cm³, every a/R★ from it): Rp/R★ 0.01158 +0.00038 −0.00031, i 89.01 +0.67 −0.44°, b 0.243 +0.105 −0.162, a/R★ 14.18 +0.31 −0.35 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 2105 m/s, mass < 12.83 M Jup (95%), e held.

![Kepler-398 b folded, Kepler](figures/Kepler-398_b_kepler_fold.svg)

## Kepler-398 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 4.76) | — | — | — | — | — | — | — | not run |
| Kepler | 113 | folded (SNR 22.3) | — | 0.01088 +0.00032 −0.00031 | 89.60 +0.25 −0.29 | 0.199 +0.134 −0.126 | 27.97 +0.77 −0.70 | 3.067 +0.078 −0.082 | 118 +7 −7 | ok, 109 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 121 transits folded at one period: T0 2455683.12252 ± 0.0028, P 11.4193592 ± 0.0000758 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.240 +0.219 −0.235 g/cm³, every a/R★ from it): Rp/R★ 0.01093 +0.00028 −0.00030, i 89.57 +0.28 −0.23°, b 0.209 +0.106 −0.138, a/R★ 28.16 +0.62 −0.70 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 1651 m/s, mass < 13.82 M Jup (95%), e held.

![Kepler-398 c folded, Kepler](figures/Kepler-398_c_kepler_fold.svg)

## Kepler-398 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 2.13) | — | — | — | — | — | — | — | not run |
| Kepler | 190 | folded (SNR 28.6) | — | 0.01234 +0.00031 −0.00031 | 88.32 +0.20 −0.18 | 0.589 +0.046 −0.054 | 20.05 +0.69 −0.62 | 2.144 +0.060 −0.061 | 152 +8 −7 | ok, 188 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455687.47512 ± 0.00178, P 6.8344215 ± 0.0000288 d, 142 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.240 +0.219 −0.235 g/cm³, every a/R★ from it): Rp/R★ 0.01251 +0.00027 −0.00029, i 88.25 +0.13 −0.15°, b 0.612 +0.040 −0.037, a/R★ 20.00 +0.44 −0.50 (not converged: the uncertainties are approximate). The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 2306 m/s, mass < 16.63 M Jup (95%), e held.

![Kepler-398 d folded, Kepler](figures/Kepler-398_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-398 b, Kepler-398 c, Kepler-398 d subtracted; 148,149 points over 1875.84 d, white noise 4946 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.67. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.96096 d | 2769 | 3.16 | 6.848 | 2 | candidate (single event: one transit carries 77% of the SNR²; odd/even depths differ by 3.3σ (1909 and 4899 ppm): an eclipsing binary at 145.9219 d?) |
| 86.47966 d | 2719 | 1.76 | 6.552 | 4 | candidate (single event: one transit carries 74% of the SNR²) |
| 54.70423 d | 2238 | 2.45 | 6.405 | 4 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 30, 3.7σ; another planet's transit or a gap's edge?)) |
| 77.77561 d | 4228 | 0.956 | 6.378 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 89.10403 d | 2487 | 2.71 | 5.782 | 3 | candidate (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-398 b, Kepler-398 c, Kepler-398 d subtracted; 92,685 points over 1461.01 d, white noise 119.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.8823 d | 84.53 | 4.4 | 7.955 | 19 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 7.5) |
| 50.12886 d | 57.61 | 5.17 | 7.008 | 27 | alias (inconsistent depths: χ²/dof 5.4) |
| 43.13455 d | 58.86 | 4.9 | 6.956 | 28 | candidate (inconsistent depths: χ²/dof 3.0) |
| 34.26151 d | 47.82 | 4.97 | 6.876 | 39 | residue (inconsistent depths: χ²/dof 4.2) |
| 28.56939 d | 36.68 | 7.11 | 6.751 | 46 | residue (inconsistent depths: χ²/dof 2.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-398 b, Kepler-398 c, Kepler-398 d subtracted; 240,900 points over 5605.67 d, white noise 121.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.88432 d | 92 | 3.71 | 7.969 | 23 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 5.8) |
| 91.36078 d | 131.3 | 2.67 | 7.923 | 18 | candidate |
| 89.79366 d | 91.92 | 4.17 | 7.439 | 16 | alias (inconsistent depths: χ²/dof 4.3) |
| 95.14624 d | 128.4 | 2.31 | 7.285 | 16 | alias (inconsistent depths: χ²/dof 4.2) |
| 84.46794 d | 121.7 | 2.04 | 7.162 | 17 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

