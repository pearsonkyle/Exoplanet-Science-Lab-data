# K2-268

Built 2026-12-24 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 444037742 | 4 | 2 min | 62,195 | 2459500 to 2460286 |
| K2 | ktwo211413752 | 3 | 29 min, 59 s | 188,492 | 2457140 to 2458302 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.019 ppt. ZTF g: no period in 3 seasons, rms beyond its errors 8.224 mmag (an upper bound). ZTF r: no period in 3 seasons, rms beyond its errors 7.219 mmag (an upper bound).

## K2-268 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.56) | — | — | — | — | — | — | — | not run |
| K2 | 90 | folded (SNR 13.1) | — | 0.01727 +0.00076 −0.00069 | 88.77 +0.82 −1.00 | 0.189 +0.148 −0.127 | 8.69 +0.26 −0.26 | 1.879 +0.072 −0.079 | 298 +27 −24 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.56; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 97 transits folded at one period: T0 2457720.30344 ± 0.00123, P 2.1516689 ± 0.00000789 d, 340 ppm in the fold.

K2 fit: Short cadence binned to 300 s in 59 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (K2; one stellar density, 2.051 +0.088 −0.086 g/cm³, every a/R★ from it): Rp/R★ 0.02076 +0.00136 −0.00126, i 88.01 +1.35 −1.63°, b 0.277 +0.228 −0.189, a/R★ 7.95 +0.11 −0.11 (not converged: the uncertainties are approximate). K2-268 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. K2-268 b and K2-268 c alone give stellar densities 3.4σ apart (2.68 and 1.80 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 d alone give stellar densities 3.2σ apart (1.80 and 2.70 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 e alone give stellar densities 3.2σ apart (1.80 and 2.75 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 7670 m/s, mass < 44.64 M Jup (95%), e held.

![K2-268 b folded, K2](figures/K2-268_b_k2_fold.svg)

## K2-268 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| K2 | 21 | folded (SNR 19.2) | — | 0.03170 +0.00071 −0.00069 | 89.87 +0.09 −0.15 | 0.046 +0.053 −0.033 | 20.25 +0.41 −0.28 | 3.623 +0.053 −0.071 | 1005 +45 −43 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 25 transits folded at one period: T0 2457719.16423 ± 0.0022, P 9.3276670 ± 0.0000613 d, 953 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (K2; one stellar density, 2.051 +0.088 −0.086 g/cm³, every a/R★ from it): Rp/R★ 0.03556 +0.00092 −0.00084, i 89.73 +0.17 −0.28°, b 0.098 +0.101 −0.065, a/R★ 21.13 +0.30 −0.30 (not converged: the uncertainties are approximate). K2-268 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. K2-268 b and K2-268 c alone give stellar densities 3.4σ apart (2.68 and 1.80 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 d alone give stellar densities 3.2σ apart (1.80 and 2.70 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 e alone give stellar densities 3.2σ apart (1.80 and 2.75 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 5847 m/s, mass < 55.7 M Jup (95%), e held.

![K2-268 c folded, K2](figures/K2-268_c_k2_fold.svg)

## K2-268 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.9) | — | — | — | — | — | — | — | not run |
| K2 | 43 | folded (SNR 8.52) | — | 0.02288 +0.00082 −0.00077 | 89.20 +0.58 −0.69 | 0.201 +0.174 −0.143 | 14.31 +0.49 −0.45 | 2.401 +0.092 −0.107 | 523 +38 −35 | ok, 42 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.9; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 47 transits folded at one period: T0 2457719.10660 ± 0.00358, P 4.5287088 ± 0.0000484 d, 263 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (K2; one stellar density, 2.051 +0.088 −0.086 g/cm³, every a/R★ from it): Rp/R★ 0.01975 +0.00209 −0.00198, i 88.30 +0.97 −1.00°, b 0.390 +0.227 −0.221, a/R★ 13.05 +0.19 −0.18 (not converged: the uncertainties are approximate). K2-268 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. K2-268 b and K2-268 c alone give stellar densities 3.4σ apart (2.68 and 1.80 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 d alone give stellar densities 3.2σ apart (1.80 and 2.70 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 e alone give stellar densities 3.2σ apart (1.80 and 2.75 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 7711 m/s, mass < 56.78 M Jup (95%), e held.

![K2-268 d folded, K2](figures/K2-268_d_k2_fold.svg)

## K2-268 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.96) | — | — | — | — | — | — | — | not run |
| K2 | 33 | folded (SNR 8) | — | 0.21331 +0.15901 −0.13065 | 86.13 +0.44 −0.53 | 1.183 +0.164 −0.137 | 17.62 +0.56 −0.63 | 0.705 +0.068 −0.064 | 45499 +93119 −38667 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.96; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 36 transits folded at one period: T0 2457718.67584 ± 0.00272, P 6.1311994 ± 0.0000496 d, 315 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (K2; one stellar density, 2.051 +0.088 −0.086 g/cm³, every a/R★ from it): Rp/R★ 0.15971 +0.14639 −0.08630, i 85.91 +0.33 −0.50°, b 1.136 +0.151 −0.094, a/R★ 15.97 +0.23 −0.23 (not converged: the uncertainties are approximate). K2-268 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. K2-268 b and K2-268 c alone give stellar densities 3.4σ apart (2.68 and 1.80 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 d alone give stellar densities 3.2σ apart (1.80 and 2.70 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 e alone give stellar densities 3.2σ apart (1.80 and 2.75 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 11060 m/s, mass < 95.15 M Jup (95%), e held.

![K2-268 e folded, K2](figures/K2-268_e_k2_fold.svg)

## K2-268 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 10.9) | — | 0.02885 +0.00105 −0.00112 | 89.90 +0.07 −0.11 | 0.078 +0.084 −0.056 | 43.00 +1.16 −0.88 | 4.771 +0.104 −0.124 | 833 +62 −63 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 11 transits folded at one period: T0 2457720.15330 ± 0.00463, P 26.2711138 ± 0.000363 d, 682 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (K2; one stellar density, 2.051 +0.088 −0.086 g/cm³, every a/R★ from it): Rp/R★ 0.02817 +0.00095 −0.00087, i 89.87 +0.08 −0.10°, b 0.100 +0.066 −0.058, a/R★ 42.14 +0.60 −0.59 (not converged: the uncertainties are approximate). K2-268 e: a grazing transit; its Rp/R★ is a lower limit. The sampler stopped before it converged (max calls reached): the uncertainties are approximate. K2-268 b and K2-268 c alone give stellar densities 3.4σ apart (2.68 and 1.80 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 d alone give stellar densities 3.2σ apart (1.80 and 2.70 g/cm³): one of them may be eccentric, or not orbit this star. K2-268 c and K2-268 e alone give stellar densities 3.2σ apart (1.80 and 2.75 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 7280 m/s, mass < 102.9 M Jup (95%), e held.

![K2-268 f folded, K2](figures/K2-268_f_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-268 b, K2-268 c, K2-268 d, K2-268 e, K2-268 f subtracted; 61,977 points over 785.177 d, white noise 6545 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.31585 d | 6099 | 1.18 | 7.055 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 55.82238 d | 6637 | 0.983 | 7.053 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 52.72839 d | 5767 | 1.5 | 6.919 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 46.13734 d | 5767 | 1.5 | 6.919 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 41.01097 d | 5767 | 1.5 | 6.919 | 2 | alias (single event: one transit carries 75% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-268 b, K2-268 c, K2-268 d, K2-268 e, K2-268 f subtracted; 187,648 points over 1162.53 d, white noise 584.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.86. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.55067 d | 2252 | 8.87 | 34.56 | 2 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 12, -9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.6σ; odd/even depths differ by 13.6σ (3129 and 1356 ppm): an eclipsing binary at 173.1013 d?) |
| 63.94858 d | 1499 | 8.71 | 32.32 | 5 | residue (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 235.4; odd/even depths differ by 25.2σ; odd/even depths differ by 25.1σ (76 and 2456 ppm): an eclipsing binary at 127.8972 d?) |
| 65.29848 d | 4834 | 1.78 | 30.95 | 2 | residue (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 17, 3.8σ; another planet's transit or a gap's edge?)) |
| 95.6425 d | 3283 | 3.97 | 30.3 | 3 | residue (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 126.8) |
| 69.85169 d | 1709 | 8.97 | 28.65 | 3 | residue (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 210.3; odd/even depths differ by 11.4σ; odd/even depths differ by 11.5σ (878 and 2276 ppm): an eclipsing binary at 139.7034 d?) |

![Periodogram, K2](figures/residual_k2.svg)

**TESS + K2:** K2-268 b, K2-268 c, K2-268 d, K2-268 e, K2-268 f subtracted; 249,626 points over 3145.71 d, white noise 6183 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.55127 d | 2253 | 8.85 | 67.45 | 2 | residue (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 12, -18.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 26.5σ; odd/even depths differ by 26.5σ (3130 and 1356 ppm): an eclipsing binary at 173.1025 d?; odd/even transits offset by -16.1 min (3.7σ): an eccentric eclipsing binary at 173.1025 d?) |
| 95.67669 d | 3273 | 4.4 | 66.45 | 5 | residue (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 245.5; odd/even depths differ by 4.5σ; odd/even transits offset by -26.1 min (14.9σ): an eccentric eclipsing binary at 191.3534 d?) |
| 63.94624 d | 1490 | 8.69 | 62.86 | 8 | residue (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 511.3; odd/even depths differ by 49.3σ; odd/even depths differ by 49.1σ (78 and 2452 ppm): an eclipsing binary at 127.8925 d?) |
| 65.29848 d | 4519 | 1.95 | 59.18 | 3 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 59.0; odd/even depths differ by 4.5σ; odd/even depths differ by 14.2σ (4654 and 966 ppm): an eclipsing binary at 130.5970 d?) |
| 40.4183 d | 3112 | 2.04 | 56.41 | 8 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 280.6; odd/even depths differ by 11.7σ; odd/even depths differ by 12.6σ (4027 and 2597 ppm): an eclipsing binary at 80.8366 d?; odd/even transits offset by -4.3 min (6.7σ): an eccentric eclipsing binary at 80.8366 d?) |

![Periodogram, TESS + K2](figures/residual_combined.svg)

## Required attribution

Work that uses these results must cite these three papers (a condition of the [licence](https://github.com/pearsonkyle/Exoplanet-Science-Lab/blob/main/LICENSE)):

- Pearson, Palafox & Griffith 2018, MNRAS, 474, 478, https://doi.org/10.1093/mnras/stx2761 ([BibTeX](https://exoplanet.science/attribution/pearson2018.bib))
- Pearson 2019, AJ, 158, 243, https://doi.org/10.3847/1538-3881/ab4e1c ([BibTeX](https://exoplanet.science/attribution/pearson2019.bib))
- Pearson et al. 2022, AJ, 164, 178, https://doi.org/10.3847/1538-3881/ac8dee ([BibTeX](https://exoplanet.science/attribution/pearson2022.bib))

