# Kepler-402

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158725491 | 9 | 30 min, 10 min, 2 min | 69,159 | 2458683 to 2460506 |
| Kepler | kplr007673192 | 17 | 29 min, 59 s | 215,539 | 2454965 to 2456415 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 8.794 ppt. ZTF g: no period in 6 seasons, rms beyond its errors 5.005 mmag (an upper bound). ZTF r: no period in 7 seasons, rms beyond its errors 3.61 mmag (an upper bound).

## Kepler-402 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 57 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 289 | folded (SNR 18.2) | — | 0.00896 +0.00023 −0.00025 | 88.95 +0.75 −0.80 | 0.182 +0.136 −0.130 | 9.89 +0.30 −0.27 | 3.068 +0.090 −0.088 | 80 +4 −5 | ok, 288 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 312 transits folded at one period: T0 2455687.91707 ± 0.00272, P 4.0287656 ± 0.0000262 d, 75.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.140 +0.110 −0.104 g/cm³, every a/R★ from it): Rp/R★ 0.01017 +0.00057 −0.00055, i 88.54 +0.99 −1.11°, b 0.251 +0.192 −0.170, a/R★ 9.93 +0.31 −0.31.

**Transits and velocities in one fit** (24 velocities: Gaia RVS, 24): the sets are too coarse for this planet: K < 4809 m/s, mass < 40.59 M Jup (95%), e held.

![Kepler-402 b folded, Kepler](figures/Kepler-402_b_kepler_fold.svg)

## Kepler-402 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 4.33) | — | — | — | — | — | — | — | not run |
| Kepler | 192 | folded (SNR 21.5) | — | 0.01054 +0.00027 −0.00028 | 89.26 +0.52 −0.60 | 0.170 +0.130 −0.119 | 13.10 +0.31 −0.38 | 3.543 +0.084 −0.086 | 111 +6 −6 | ok, 192 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 206 transits folded at one period: T0 2455690.66193 ± 0.00277, P 6.1247523 ± 0.0000406 d, 111 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.140 +0.110 −0.104 g/cm³, every a/R★ from it): Rp/R★ 0.01109 +0.00052 −0.00054, i 89.03 +0.66 −0.75°, b 0.225 +0.166 −0.153, a/R★ 13.13 +0.41 −0.41.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 4664 m/s, mass < 45.63 M Jup (95%), e held.

![Kepler-402 c folded, Kepler](figures/Kepler-402_c_kepler_fold.svg)

## Kepler-402 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 3.6) | — | — | — | — | — | — | — | not run |
| Kepler | 129 | folded (SNR 14.5) | — | 0.00921 +0.00035 −0.00033 | 88.91 +0.59 −0.48 | 0.330 +0.129 −0.176 | 17.11 +0.61 −0.61 | 3.782 +0.141 −0.140 | 85 +7 −6 | ok, 128 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455693.10199 ± 0.00333, P 8.9211557 ± 0.000071 d, 84.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.140 +0.110 −0.104 g/cm³, every a/R★ from it): Rp/R★ 0.00809 +0.00083 −0.00076, i 88.74 +0.78 −0.68°, b 0.371 +0.199 −0.227, a/R★ 16.87 +0.53 −0.53.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 6660 m/s, mass < 75.48 M Jup (95%), e held.

![Kepler-402 d folded, Kepler](figures/Kepler-402_d_kepler_fold.svg)

## Kepler-402 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 17.9) | — | 0.01062 +0.00033 −0.00034 | 89.26 +0.48 −0.40 | 0.259 +0.128 −0.167 | 20.00 +0.63 −0.69 | 4.173 +0.093 −0.100 | 113 +7 −7 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 114 transits folded at one period: T0 2455688.86219 ± 0.00364, P 11.2429198 ± 0.0000978 d, 111 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.140 +0.110 −0.104 g/cm³, every a/R★ from it): Rp/R★ 0.01094 +0.00066 −0.00060, i 88.84 +0.62 −0.43°, b 0.398 +0.140 −0.210, a/R★ 19.68 +0.61 −0.62.

**Transits and velocities in one fit** (26 velocities: Gaia RVS, 26): the sets are too coarse for this planet: K < 5793 m/s, mass < 69.6 M Jup (95%), e held.

![Kepler-402 e folded, Kepler](figures/Kepler-402_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-402 b, Kepler-402 c, Kepler-402 d, Kepler-402 e subtracted; 68,810 points over 1822.93 d, white noise 4962 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.49726 d | 62980 | 5.43 | 123.3 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 43, 234.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 164.0σ; odd/even depths differ by 163.6σ (175216 and 708 ppm): an eclipsing binary at 74.9945 d?) |
| 34.5092 d | 53920 | 5.29 | 122.3 | 5 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 47, 281.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 136.2σ; odd/even depths differ by 138.2σ (122521 and 1665 ppm): an eclipsing binary at 69.0184 d?) |
| 24.21309 d | 48710 | 5.1 | 114.2 | 6 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 67, 285.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 142.5σ; odd/even depths differ by 142.1σ (125221 and 819 ppm): an eclipsing binary at 48.4262 d?) |
| 27.10811 d | 38350 | 4.89 | 100.3 | 9 | threshold (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 11692.4; odd/even depths differ by 69.5σ; odd/even depths differ by 69.8σ (2304 and 58064 ppm): an eclipsing binary at 54.2162 d?) |
| 31.3811 d | 36690 | 5.13 | 98.84 | 8 | candidate (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 52, 295.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 92.5σ; odd/even depths differ by 92.1σ (273 and 68853 ppm): an eclipsing binary at 62.7622 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-402 b, Kepler-402 c, Kepler-402 d, Kepler-402 e subtracted; 214,951 points over 1450.04 d, white noise 119.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.53401 d | 64.53 | 4 | 8.07 | 70 | threshold |
| 70.15904 d | 97.96 | 5.42 | 6.839 | 17 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 9, 5.8σ; another planet's transit or a gap's edge?)) |
| 19.89027 d | 58.54 | 4.05 | 6.81 | 59 | candidate |
| 33.06835 d | 74.54 | 3.91 | 6.737 | 37 | alias |
| 8.267451 d | 39.68 | 2.68 | 6.047 | 141 | alias (odd/even depths differ by 5.0σ; odd/even depths differ by 4.9σ (9 and 73 ppm): an eclipsing binary at 16.5349 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-402 b, Kepler-402 c, Kepler-402 d, Kepler-402 e subtracted; 283,788 points over 5541.79 d, white noise 125 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 47.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.89363 d | 58.33 | 10.1 | 6.035 | 26 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 11, 9.6σ; another planet's transit or a gap's edge?)) |
| 58.475 d | 63.79 | 9.47 | 6.008 | 24 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 11, 9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (108 and 32 ppm): an eclipsing binary at 116.9500 d?) |
| 34.49457 d | 84.72 | 1.41 | 5.194 | 38 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 155, 14.1σ; another planet's transit or a gap's edge?)) |
| 27.10335 d | 51.95 | 3.28 | 4.837 | 51 | candidate (one transit deviates (epoch 198, -15.9σ; another planet's transit or a gap's edge?)) |
| 41.09175 d | 32.79 | 13.2 | 4.652 | 36 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

