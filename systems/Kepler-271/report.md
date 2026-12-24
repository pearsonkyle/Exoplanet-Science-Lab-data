# Kepler-271

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164414655 | 11 | 30 min, 2 min, 10 min, 3 min | 137,010 | 2458683 to 2460533 |
| Kepler | kplr008280511 | 18 | 29 min, 59 s | 157,148 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 5.254 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 2 seasons, rms beyond its errors 10.73 mmag (an upper bound).

## Kepler-271 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.32) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | folded (SNR 29) | — | 0.01302 +0.00030 −0.00028 | 89.15 +0.48 −0.37 | 0.335 +0.122 −0.186 | 22.63 +1.00 −1.19 | 3.365 +0.053 −0.048 | 169 +8 −7 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 133 transits folded at one period: T0 2455687.87084 ± 0.00296, P 10.4354785 ± 0.0000727 d, 161 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.895 +0.236 −0.217 g/cm³, every a/R★ from it): Rp/R★ 0.01321 +0.00040 −0.00039, i 88.91 +0.34 −0.29°, b 0.424 +0.090 −0.124, a/R★ 22.18 +0.88 −0.88.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 6983 m/s, mass < 72.8 M Jup (95%), e held.

![Kepler-271 b folded, Kepler](figures/Kepler-271_b_kepler_fold.svg)

## Kepler-271 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| Kepler | 172 | folded (SNR 20.8) | — | 0.01009 +0.00031 −0.00028 | 89.39 +0.42 −0.51 | 0.186 +0.148 −0.125 | 17.36 +0.59 −0.65 | 3.203 +0.117 −0.091 | 102 +6 −6 | ok, 174 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 188 transits folded at one period: T0 2455687.60971 ± 0.00277, P 7.4108116 ± 0.0000484 d, 98.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.895 +0.236 −0.217 g/cm³, every a/R★ from it): Rp/R★ 0.01037 +0.00040 −0.00041, i 89.41 +0.40 −0.52°, b 0.183 +0.152 −0.123, a/R★ 17.65 +0.70 −0.70.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 6717 m/s, mass < 64.54 M Jup (95%), e held.

![Kepler-271 c folded, Kepler](figures/Kepler-271_c_kepler_fold.svg)

## Kepler-271 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 2.63) | — | — | — | — | — | — | — | not run |
| Kepler | 242 | folded (SNR 11.2) | — | 0.00725 +0.00037 −0.00036 | 88.76 +0.82 −0.71 | 0.307 +0.159 −0.201 | 14.11 +0.62 −0.69 | 2.704 +0.120 −0.116 | 53 +5 −5 | ok, 247 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.63; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 264 transits folded at one period: T0 2455687.67860 ± 0.00231, P 5.2497493 ± 0.0000285 d, 50.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.895 +0.236 −0.217 g/cm³, every a/R★ from it): Rp/R★ 0.00736 +0.00058 −0.00059, i 88.34 +0.85 −0.61°, b 0.406 +0.144 −0.203, a/R★ 14.03 +0.56 −0.56.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 8463 m/s, mass < 73.16 M Jup (95%), e held.

![Kepler-271 d folded, Kepler](figures/Kepler-271_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-271 b, Kepler-271 c, Kepler-271 d subtracted; 136,263 points over 1849.77 d, white noise 5711 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 74.3. Listed: 97.48107 d (344700 ppm, SNR 429.3, 2 transits); 61.24272 d (220600 ppm, SNR 228.1, 2 transits); 96.23918 d (230200 ppm, SNR 227.6, 2 transits); 13.72212 d (19900 ppm, SNR 119.5, 19 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.48107 d | 344700 | 4.53 | 429.3 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, -207.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 255.7σ; odd/even depths differ by 256.7σ (59819 and 494642 ppm): an eclipsing binary at 194.9621 d?) |
| 63.8525 d | 119700 | 4.53 | 249.7 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 93448.1; odd/even depths differ by 431.8σ; odd/even depths differ by 432.0σ (5542 and 494666 ppm): an eclipsing binary at 127.7050 d?) |
| 68.83249 d | 103900 | 4.53 | 229.8 | 4 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 64930.9; odd/even depths differ by 326.3σ; odd/even depths differ by 326.6σ (948 and 315947 ppm): an eclipsing binary at 137.6650 d?) |
| 61.24272 d | 220600 | 2.99 | 228.1 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, -111.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 136.4σ; odd/even depths differ by 135.9σ (314462 and 35391 ppm): an eclipsing binary at 122.4854 d?) |
| 96.23918 d | 230200 | 2.75 | 227.6 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, -111.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 136.4σ; odd/even depths differ by 136.4σ (36012 and 328237 ppm): an eclipsing binary at 192.4784 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-271 b, Kepler-271 c, Kepler-271 d subtracted; 156,764 points over 1470.42 d, white noise 139.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.45321 d | 55.68 | 4.27 | 8.941 | 75 | threshold |
| 21.72101 d | 72.3 | 2.81 | 8.345 | 58 | threshold |
| 43.44101 d | 74.37 | 4.53 | 7.471 | 28 | threshold |
| 4.090048 d | 28.34 | 2.62 | 7.297 | 314 | threshold |
| 8.726752 d | 34.04 | 3.37 | 6.818 | 147 | alias (odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (6 and 62 ppm): an eclipsing binary at 17.4535 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-271 b, Kepler-271 c, Kepler-271 d subtracted; 293,059 points over 5579.6 d, white noise 149.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 80.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.88659 d | 149.1 | 4.45 | 10.19 | 16 | candidate (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 16575.9; odd/even depths differ by 6.9σ; odd/even depths differ by 6.8σ (51 and 251 ppm): an eclipsing binary at 195.7732 d?) |
| 71.52181 d | 93.69 | 5.16 | 8.117 | 21 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 77, 496.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (134 and 44 ppm): an eclipsing binary at 143.0436 d?) |
| 70.69181 d | 104.7 | 4.34 | 8.101 | 23 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 78, 497.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (38 and 162 ppm): an eclipsing binary at 141.3836 d?) |
| 44.17809 d | 74.22 | 4.56 | 7.875 | 36 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 125, 500.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (124 and 32 ppm): an eclipsing binary at 88.3562 d?) |
| 73.19862 d | 101.4 | 4.79 | 7.766 | 20 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 75, 496.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (149 and 41 ppm): an eclipsing binary at 146.3972 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

