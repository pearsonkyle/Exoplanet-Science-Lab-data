# Kepler-37

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164652245 | 10 | 2 min, 30 min | 162,601 | 2458683 to 2460559 |
| Kepler | kplr008478994 | 42 | 29 min, 59 s | 1,546,302 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 0.6902 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-37 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 96 | folded (SNR 9.88) | — | 0.00369 +0.00031 −0.00029 | 89.22 +0.47 −0.43 | 0.379 +0.203 −0.228 | 27.83 +0.92 −0.87 | 3.387 +0.231 −0.362 | 14 +2 −2 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455685.41285 ± 0.00383, P 13.3675726 ± 0.000121 d, 14.6 ppm in the fold.

Kepler fit: 48 of 96 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.303 +0.275 −0.196 g/cm³, every a/R★ from it): Rp/R★ 0.00471 +0.00135 −0.00125, i 86.66 +1.77 −1.86°, b 1.628 +0.914 −0.862, a/R★ 27.91 +1.08 −0.81. Kepler-37 b: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (220 velocities: HIRES · Weiss 2024, 108; HARPN HARPN · DRS 3.3.12, 112; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): the amplitude is not measured: K < 1.039 m/s, mass < 0.008573 M Jup (95%), e 0.404 +0.293 −0.257 (consistent with zero: under 0.865 at 95%). The catalogue: K 0.25 m/s, 0.00248562 M Jup, e 0.098. Also fitted as velocity signals: Kepler-37 e (K 0.9 m/s), Kepler-37 d (K 0.5 m/s), Kepler-37 c (K 0.3 m/s).

![Kepler-37 b folded, Kepler](figures/Kepler-37_b_kepler_fold.svg)

## Kepler-37 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 4.36) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | 55 | 7.78 | 0.00887 +0.00015 −0.00015 | 89.31 +0.12 −0.11 | 0.458 +0.058 −0.070 | 38.13 +1.31 −1.31 | 3.832 +0.049 −0.031 | 79 +3 −3 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.36; 7.1 and above the same search at other phases are needed).

Kepler fit: 28 of 55 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 55 times over 3.9 yr; T0 2455727.801919 ± 0.001130, P 21.30189266 ± 7.2e-5 d; χ²ᵣ 3.145, scatter 21.73 min (median error 7.78 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -13570 ± 11500 ms/yr (ΔBIC -0.4002).

![O − C of Kepler-37 c](figures/Kepler-37_c_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.303 +0.275 −0.196 g/cm³, every a/R★ from it): Rp/R★ 0.00866 +0.00027 −0.00030, i 89.24 +0.16 −0.11°, b 0.505 +0.062 −0.087, a/R★ 38.08 +1.46 −1.11. Kepler-37 b: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (222 velocities: HIRES · Weiss 2024, 108; HARPN HARPN · DRS 3.3.12, 114; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): the amplitude is not measured: K < 0.9441 m/s, mass < 0.009485 M Jup (95%), e 0.250 +0.307 −0.167 (consistent with zero: under 0.679 at 95%). The catalogue: K 0.34 m/s, 0.00409026 M Jup, e 0.099. Also fitted as velocity signals: Kepler-37 e (K 0.9 m/s), Kepler-37 d (K 0.6 m/s), Kepler-37 b (K 0.3 m/s).

![Kepler-37 c folded, Kepler](figures/Kepler-37_c_kepler_fold.svg)

## Kepler-37 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 9.26 | 0.02412 +0.00076 −0.00075 | 89.46 +0.08 −0.07 | 0.546 +0.050 −0.063 | 57.66 +2.19 −1.85 | 4.560 +0.114 −0.099 | 582 +37 −36 | ok, 5 windows |
| Kepler | 33 | 31 | 0.79 | 0.02344 +0.00015 −0.00015 | 89.47 +0.05 −0.05 | 0.544 +0.032 −0.034 | 58.73 +1.49 −1.51 | 4.486 +0.012 −0.010 | 549 +7 −7 | ok, 31 windows |

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**All missions on one line:** 36 times over 14.7 yr; T0 2455724.510185 ± 0.000100, P 39.79223486 ± 9.9e-6 d; χ²ᵣ 0.9905, scatter 2.946 min (median error 0.84 min). No flag.

No period stands out in the O − C.

Period change (not significant): 718.2 ± 323 ms/yr (ΔBIC -1.351).

![O − C of Kepler-37 d](figures/Kepler-37_d_oc.svg)

**Kepler and TESS in one fit** (Kepler 31 transits, TESS 5 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.02344 +0.00018 −0.00019, i 89.47 +0.06 −0.05°, P 39.792235503 d (+9.7e-6 −9.9e-6), converged. Each mission alone: Kepler 0.0234365 ± 0.00015, TESS 0.0241183 ± 0.000757 (0.88σ apart).

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.303 +0.275 −0.196 g/cm³, every a/R★ from it): Rp/R★ 0.02362 +0.00019 −0.00020, i 89.44 +0.07 −0.05°, b 0.567 +0.033 −0.048, a/R★ 57.77 +2.22 −1.68. Kepler-37 b: a grazing transit; its Rp/R★ is a lower limit.

**Transits and velocities in one fit** (225 velocities: HIRES · Weiss 2024, 110; HARPN HARPN · DRS 3.3.12, 115; left out as too coarse for this planet: MARVELS · Thomas 2016, MARVELS · Thomas 2016 (2), Gaia RVS): the amplitude is not measured: K < 1.55 m/s, mass < 0.0172 M Jup (95%), e 0.382 +0.329 −0.173 (consistent with zero: under 0.744 at 95%). The catalogue: K 0.44 m/s, 0.0062927 M Jup, e 0.1. Also fitted as velocity signals: Kepler-37 e (K 1.1 m/s), Kepler-37 c (K 0.5 m/s), Kepler-37 b (K 0.3 m/s).

**Long baseline:** 36 times over 14.71 yr (Kepler 31, TESS 5): dP/dt 718.2 ± 323 ms/yr (ΔBIC -1.351). No flag.

![All published times of Kepler-37 d](figures/Kepler-37_d_baseline.svg)

![Kepler-37 d folded, TESS](figures/Kepler-37_d_tess_fold.svg)

![Kepler-37 d folded, Kepler](figures/Kepler-37_d_kepler_fold.svg)

## Kepler-37 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.32) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | not recovered (fold SNR 3.68) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.68; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-37 b, Kepler-37 c, Kepler-37 d, Kepler-37 e, TOI-5980.01 subtracted; 161,891 points over 1875.75 d, white noise 708.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.59032 d | 430.1 | 2.38 | 6.325 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 47.15585 d | 430 | 2.38 | 6.325 | 2 | unstable (single event: one transit carries 63% of the SNR²) |
| 94.3117 d | 429.6 | 2.38 | 6.319 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 78.08882 d | 431.6 | 2.19 | 6.182 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 26.04391 d | 242.3 | 1.17 | 5.218 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-37 b, Kepler-37 c, Kepler-37 d, Kepler-37 e, TOI-5980.01 subtracted; 1,539,968 points over 1470.43 d, white noise 99.64 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.22. Listed: 69.77441 d (67.44 ppm, SNR 22.16, 16 transits); 72.53428 d (95.66 ppm, SNR 20.22, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.60068 d | 115.5 | 3.33 | 24.78 | 11 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 59.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.6σ; odd/even depths differ by 15.5σ (22 and 172 ppm): an eclipsing binary at 195.2014 d?) |
| 95.21224 d | 96.83 | 3.47 | 23.61 | 13 | alias (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 338.2; odd/even depths differ by 16.0σ; odd/even depths differ by 15.2σ (35 and 160 ppm): an eclipsing binary at 190.4245 d?) |
| 91.78017 d | 87.54 | 3.72 | 22.48 | 13 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 342.5; odd/even depths differ by 21.3σ; odd/even depths differ by 21.0σ (27 and 197 ppm): an eclipsing binary at 183.5603 d?) |
| 80.88128 d | 96.6 | 2.55 | 22.18 | 15 | residue (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 290.5; odd/even depths differ by 14.1σ; odd/even depths differ by 14.0σ (32 and 154 ppm): an eclipsing binary at 161.7626 d?) |
| 69.77441 d | 67.44 | 5.02 | 22.16 | 16 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 62.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.2σ; odd/even depths differ by 17.2σ (115 and 10 ppm): an eclipsing binary at 139.5488 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-37 b, Kepler-37 c, Kepler-37 d, Kepler-37 e, TOI-5980.01 subtracted; 1,702,528 points over 5605.57 d, white noise 100.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.14. Listed: 97.59687 d (132.4 ppm, SNR 27.05, 12 transits); 91.77896 d (109.1 ppm, SNR 24.91, 18 transits); 69.77359 d (66.31 ppm, SNR 24.59, 19 transits); 62.19149 d (48.08 ppm, SNR 21.48, 25 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.59687 d | 132.4 | 2.71 | 27.05 | 12 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 66.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.3σ; odd/even depths differ by 17.1σ (23 and 197 ppm): an eclipsing binary at 195.1937 d?) |
| 91.77896 d | 109.1 | 2.66 | 24.91 | 18 | threshold (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 306.7; odd/even depths differ by 22.8σ; odd/even depths differ by 22.8σ (33 and 240 ppm): an eclipsing binary at 183.5579 d?) |
| 69.77359 d | 66.31 | 5.42 | 24.59 | 19 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 70.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.7σ; odd/even depths differ by 18.8σ (112 and 11 ppm): an eclipsing binary at 139.5472 d?) |
| 95.21273 d | 106.6 | 2.69 | 24.03 | 16 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 269.4; odd/even depths differ by 13.4σ; odd/even depths differ by 13.4σ (45 and 164 ppm): an eclipsing binary at 190.4255 d?) |
| 62.19149 d | 48.08 | 5.66 | 21.48 | 25 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 21, 72.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.0σ; odd/even depths differ by 16.9σ (83 and 7 ppm): an eclipsing binary at 124.3830 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

