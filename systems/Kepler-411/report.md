# Kepler-411

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399954349 | 12 | 2 min | 200,580 | 2458683 to 2460559 |
| Kepler | kplr011551692 | 23 | 29 min, 59 s | 591,423 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 9.838 d in 7 of 12 sectors; 5-95 % range 9.082 ppt. ZTF g: 10.46 d in 1 of 1 seasons (not reliable), rms beyond its errors 7.059 mmag (an upper bound). Rotation period: **9.838 d** (TESS).

## Kepler-411 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 96 | folded (SNR 11.7) | — | 0.02525 +0.00122 −0.00119 | 87.81 +0.87 −0.70 | 0.409 +0.113 −0.156 | 10.62 +0.40 −0.39 | 2.026 +0.095 −0.078 | 637 +63 −59 | ok, 96 windows |
| Kepler | 327 | 306 | 4.22 | 0.02398 +0.00026 −0.00024 | 88.62 +0.82 −0.79 | 0.228 +0.119 −0.134 | 10.59 +0.23 −0.37 | 1.955 +0.010 −0.011 | 575 +13 −11 | ok, not converged, 153 windows |

TESS: too shallow to time transit by transit; all 113 transits folded at one period: T0 2459622.08688 ± 0.00155, P 3.0051833 ± 0.0000086 d, 668 ppm in the fold.

Kepler fit: 153 of 306 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 306 times over 4.0 yr; T0 2455862.635216 ± 0.000130, P 3.00515804 ± 9.7e-7 d; χ²ᵣ 1.051, scatter 6.962 min (median error 4.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): 213.9 ± 170 ms/yr (ΔBIC 4.067).

![O − C of Kepler-411 b](figures/Kepler-411_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.670 +0.113 −0.088 g/cm³, every a/R★ from it): Rp/R★ 0.02584 +0.00033 −0.00035, i 85.95 +0.21 −0.17°, b 0.654 +0.019 −0.021, a/R★ 9.27 +0.21 −0.17 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-411 b and Kepler-411 d alone give stellar densities 4.7σ apart (2.49 and 1.43 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-411 c and Kepler-411 d alone give stellar densities 3.9σ apart (2.25 and 1.43 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 784.8 m/s, mass < 4.958 M Jup (95%), e held.

![Kepler-411 b folded, TESS](figures/Kepler-411_b_tess_fold.svg)

![Kepler-411 b folded, Kepler](figures/Kepler-411_b_kepler_fold.svg)

## Kepler-411 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | folded (SNR 20.8) | — | 0.04098 +0.00119 −0.00130 | 88.83 +0.40 −0.29 | 0.415 +0.084 −0.134 | 20.12 +0.80 −0.78 | 2.839 +0.080 −0.061 | 1679 +99 −105 | ok, 38 windows |
| Kepler | 124 | 119 | 2.35 | 0.04047 +0.00044 −0.00036 | 89.09 +0.46 −0.33 | 0.275 +0.089 −0.134 | 19.41 +0.54 −0.60 | 2.787 +0.011 −0.011 | 1637 +36 −29 | ok, not converged, 119 windows |

TESS: too shallow to time transit by transit; all 46 transits folded at one period: T0 2459621.88124 ± 0.00242, P 7.8344459 ± 0.000035 d, 1520 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 47 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 119 times over 3.9 yr; T0 2455924.022320 ± 0.000150, P 7.83442559 ± 3.3e-6 d; χ²ᵣ 1.944, scatter 4.833 min (median error 2.35 min). Flags: excess scatter, period change candidate.

No period stands out in the O − C.

Period change (a candidate, not a detection; a companion's pull along the line of sight gives the same curve): -3309 ± 591 ms/yr (ΔBIC -56.09).

![O − C of Kepler-411 c](figures/Kepler-411_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.670 +0.113 −0.088 g/cm³, every a/R★ from it): Rp/R★ 0.04277 +0.00034 −0.00033, i 87.97 +0.12 −0.10°, b 0.622 +0.019 −0.022, a/R★ 17.56 +0.39 −0.31 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-411 b and Kepler-411 d alone give stellar densities 4.7σ apart (2.49 and 1.43 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-411 c and Kepler-411 d alone give stellar densities 3.9σ apart (2.25 and 1.43 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 1873 m/s, mass < 16.64 M Jup (95%), e held.

**Long baseline:** 130 times over 15.27 yr (Kepler 119, TESS 11): dP/dt 185.1 ± 81 ms/yr (ΔBIC -0.3589). No flag.

![All published times of Kepler-411 c](figures/Kepler-411_c_baseline.svg)

![Kepler-411 c folded, TESS](figures/Kepler-411_c_tess_fold.svg)

![Kepler-411 c folded, Kepler](figures/Kepler-411_c_kepler_fold.svg)

## Kepler-411 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 5.39) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | 16 | 20.4 | 0.02920 +0.00045 −0.00049 | 89.95 +0.04 −0.05 | 0.048 +0.051 −0.037 | 63.45 +1.20 −0.99 | 6.682 +0.115 −0.128 | 852 +26 −28 | ok, not converged, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.39; 7.1 and above the same search at other phases are needed).

Kepler: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 16 times over 3.5 yr; T0 2455855.217010 ± 0.053800, P 58.03367972 ± 9.3e-3 d; χ²ᵣ 300.6, scatter 323.6 min (median error 20.4 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1272000 ± 1660000 ms/yr (ΔBIC -174.6).

![O − C of Kepler-411 d](figures/Kepler-411_d_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.670 +0.113 −0.088 g/cm³, every a/R★ from it): Rp/R★ 0.02926 +0.00038 −0.00037, i 89.95 +0.03 −0.05°, b 0.056 +0.052 −0.039, a/R★ 66.74 +1.48 −1.19 (not converged: the uncertainties are approximate). The sampler stopped before it converged (max calls reached): the uncertainties are approximate. Kepler-411 b and Kepler-411 d alone give stellar densities 4.7σ apart (2.49 and 1.43 g/cm³): one of them may be eccentric, or not orbit this star. Kepler-411 c and Kepler-411 d alone give stellar densities 3.9σ apart (2.25 and 1.43 g/cm³): one of them may be eccentric, or not orbit this star.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 1564 m/s, mass < 27.52 M Jup (95%), e held.

![Kepler-411 d folded, Kepler](figures/Kepler-411_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-411 b, Kepler-411 c, Kepler-411 d subtracted; 199,646 points over 1875.85 d, white noise 2576 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.8183 d | 1975 | 3.99 | 10.66 | 4 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 18.8; odd/even depths differ by 4.6σ; odd/even depths differ by 4.5σ (607 and 2494 ppm): an eclipsing binary at 131.6366 d?) |
| 68.49138 d | 4085 | 2.62 | 10.24 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 16, -3.9σ; another planet's transit or a gap's edge?)) |
| 79.02169 d | 2504 | 2.84 | 10.04 | 4 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 20.4; odd/even depths differ by 6.6σ; odd/even depths differ by 6.4σ (3702 and 449 ppm): an eclipsing binary at 158.0434 d?) |
| 93.33276 d | 1718 | 5.58 | 9.336 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 83.76811 d | 2325 | 2.85 | 9.228 | 4 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 8, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.3σ (1123 and 5110 ppm): an eclipsing binary at 167.5362 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-411 b, Kepler-411 c, Kepler-411 d subtracted; 588,851 points over 1470.43 d, white noise 97.63 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.03613 d | 337.8 | 7.11 | 19.39 | 49 | threshold (inconsistent depths: χ²/dof 10.5; secondary eclipse at phase 0.730, 73% of the transit's depth (SNR 14.0): a companion that bright is a star (eclipsing binary)) |
| 62.6707 d | 545.2 | 7.04 | 15.95 | 13 | unstable (inconsistent depths: χ²/dof 37.4; odd/even depths differ by 3.9σ; odd/even depths differ by 4.1σ (738 and 458 ppm): an eclipsing binary at 125.3414 d?; odd/even transits offset by -128.3 min (7.7σ): an eccentric eclipsing binary at 125.3414 d?) |
| 31.33261 d | 380.7 | 3.37 | 15.53 | 31 | residue (inconsistent depths: χ²/dof 35.3; odd/even depths differ by 11.0σ; odd/even depths differ by 11.1σ (706 and 156 ppm): an eclipsing binary at 62.6652 d?) |
| 10.51807 d | 170.5 | 7.91 | 13.87 | 94 | alias (inconsistent depths: χ²/dof 7.7; odd/even depths differ by 12.4σ; odd/even depths differ by 11.5σ (35 and 320 ppm): an eclipsing binary at 21.0361 d?; secondary eclipse at phase 0.465, 61% of the transit's depth (SNR 8.5): a companion that bright is a star (eclipsing binary)) |
| 1.756091 d | 61.68 | 9.38 | 13.35 | 563 | threshold (inconsistent depths: χ²/dof 4.0; odd/even depths differ by 4.9σ; odd/even depths differ by 4.9σ (84 and 39 ppm): an eclipsing binary at 3.5122 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-411 b, Kepler-411 c, Kepler-411 d subtracted; 786,819 points over 5605.67 d, white noise 383.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.0363 d | 326.5 | 7.32 | 23.06 | 65 | threshold (inconsistent depths: χ²/dof 11.3; secondary eclipse at phase 0.732, 75% of the transit's depth (SNR 17.1): a companion that bright is a star (eclipsing binary)) |
| 62.66835 d | 549.2 | 7.04 | 19.66 | 19 | unstable (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 43.2; odd/even depths differ by 4.0σ; odd/even depths differ by 5.0σ (721 and 443 ppm): an eclipsing binary at 125.3367 d?; odd/even transits offset by -93.0 min (6.4σ): an eccentric eclipsing binary at 125.3367 d?) |
| 10.5178 d | 189.6 | 5.81 | 17.79 | 122 | alias (inconsistent depths: χ²/dof 10.3; odd/even depths differ by 16.5σ; odd/even depths differ by 15.0σ (40 and 360 ppm): an eclipsing binary at 21.0356 d?; secondary eclipse at phase 0.457, 66% of the transit's depth (SNR 11.8): a companion that bright is a star (eclipsing binary)) |
| 42.07276 d | 361 | 6.27 | 17.65 | 32 | alias (inconsistent depths: χ²/dof 17.4; secondary eclipse at phase 0.500, 94% of the transit's depth (SNR 16.3): a companion that bright is a star (eclipsing binary)) |
| 1.756209 d | 85.33 | 3.21 | 17.63 | 716 | variability (inconsistent depths: χ²/dof 4.8; odd/even depths differ by 5.9σ; odd/even depths differ by 5.7σ (116 and 61 ppm): an eclipsing binary at 3.5124 d?; odd/even transits offset by 73.8 min (4.8σ): an eccentric eclipsing binary at 3.5124 d?; secondary eclipse at phase 0.114, 40% of the transit's depth (SNR 7.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

