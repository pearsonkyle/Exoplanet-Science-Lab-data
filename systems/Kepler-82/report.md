# Kepler-82

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63372898 | 8 | 2 min | 149,009 | 2459391 to 2460559 |
| Kepler | kplr007366258 | 37 | 29 min, 59 s | 1,289,827 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 8 sectors; 5-95 % range 34.49 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 5.059 mmag (an upper bound). ZTF r: 7.579 d in 2 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-82 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.83) | — | — | — | — | — | — | — | not run |
| Kepler | 50 | 49 | 6.14 | 0.04129 +0.00058 −0.00066 | 89.09 +0.10 −0.09 | 0.658 +0.035 −0.050 | 41.30 +1.91 −1.77 | 3.964 +0.043 −0.044 | 1705 +48 −54 | ok, not converged, 49 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.83; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 34 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 49 times over 3.9 yr; T0 2455741.118833 ± 0.001580, P 26.44435822 ± 1.0e-4 d; χ²ᵣ 6.414, scatter 15.96 min (median error 6.14 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 999.99 d, half-amplitude 19.77 ± 1.39 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 2.64e-11.

![O − C of Kepler-82 b](figures/Kepler-82_b_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.864 +0.073 −0.128 g/cm³, every a/R★ from it): Rp/R★ 0.04248 +0.00053 −0.00055, i 89.07 +0.03 −0.05°, b 0.668 +0.021 −0.015, a/R★ 41.00 +0.53 −0.96.

**Velocities:** no velocities.

![Kepler-82 b folded, Kepler](figures/Kepler-82_b_kepler_fold.svg)

## Kepler-82 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | 26 | 4.54 | 0.05408 +0.00052 −0.00049 | 89.86 +0.10 −0.13 | 0.158 +0.137 −0.113 | 63.30 +0.83 −1.90 | 6.463 +0.043 −0.038 | 2925 +57 −53 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 18 windows (the model integrates over the longer exposure).

**All missions on one line:** 26 times over 3.8 yr; T0 2455780.154504 ± 0.006860, P 51.53896214 ± 8.5e-4 d; χ²ᵣ 119.4, scatter 48.75 min (median error 4.54 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1220.9 d, half-amplitude 64.45 ± 1.37 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.12e-7 (near the sampling: an alias is possible).

![O − C of Kepler-82 c](figures/Kepler-82_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.864 +0.073 −0.128 g/cm³, every a/R★ from it): Rp/R★ 0.05511 +0.00050 −0.00048, i 89.86 +0.09 −0.11°, b 0.151 +0.114 −0.103, a/R★ 63.97 +0.83 −1.50.

**Velocities:** no velocities.

![Kepler-82 c folded, Kepler](figures/Kepler-82_c_kepler_fold.svg)

## Kepler-82 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 87 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 526 | folded (SNR 25.7) | — | 0.01490 +0.00053 −0.00058 | 88.82 +0.75 −0.96 | 0.168 +0.138 −0.108 | 8.23 +0.32 −0.28 | 2.204 +0.079 −0.096 | 222 +16 −17 | ok, 132 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 573 transits folded at one period: T0 2455694.88108 ± 0.00194, P 2.3829559 ± 0.000011 d, 212 ppm in the fold.

Kepler fit: 132 of 526 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.864 +0.073 −0.128 g/cm³, every a/R★ from it): Rp/R★ 0.01260 +0.00301 −0.00204, i 85.68 +2.47 −1.97°, b 0.621 +0.278 −0.358, a/R★ 8.24 +0.11 −0.19.

**Velocities:** no velocities.

![Kepler-82 d folded, Kepler](figures/Kepler-82_d_kepler_fold.svg)

## Kepler-82 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| Kepler | 214 | folded (SNR 49.3) | — | 0.02357 +0.00062 −0.00052 | 89.25 +0.52 −0.51 | 0.199 +0.130 −0.138 | 15.28 +0.42 −0.48 | 2.949 +0.058 −0.059 | 556 +29 −24 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 232 transits folded at one period: T0 2455695.76080 ± 0.00252, P 5.9022596 ± 0.0000352 d, 564 ppm in the fold.

Kepler fit: 71 of 213 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 1.864 +0.073 −0.128 g/cm³, every a/R★ from it): Rp/R★ 0.02513 +0.00114 −0.00107, i 88.55 +0.52 −0.42°, b 0.381 +0.105 −0.136, a/R★ 15.09 +0.19 −0.35.

**Velocities:** no velocities.

![Kepler-82 e folded, Kepler](figures/Kepler-82_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-82 b, Kepler-82 c, Kepler-82 d, Kepler-82 e subtracted; 148,478 points over 1168.55 d, white noise 41750 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.14107 d | 24010 | 1.39 | 6.525 | 4 | unstable |
| 44.80858 d | 17300 | 1.39 | 6.031 | 5 | candidate |
| 4.504985 d | 5283 | 1.15 | 4.879 | 47 | unstable |
| 6.566999 d | 7082 | 0.93 | 4.79 | 31 | alias |
| 4.78373 d | 5842 | 1.03 | 4.725 | 40 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-82 b, Kepler-82 c, Kepler-82 d, Kepler-82 e subtracted; 1,286,523 points over 1459.46 d, white noise 1791 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.07066 d | 648.5 | 0.901 | 9.16 | 12 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 19, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.4σ (884 and 402 ppm): an eclipsing binary at 152.1413 d?) |
| 99.47364 d | 1032 | 0.516 | 9.032 | 9 | threshold (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 31.6; odd/even depths differ by 4.3σ; odd/even depths differ by 4.2σ (544 and 1465 ppm): an eclipsing binary at 198.9473 d?) |
| 32.50808 d | 376.9 | 0.868 | 7.535 | 27 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 44, 14.1σ; another planet's transit or a gap's edge?)) |
| 87.81131 d | 385.2 | 2.03 | 7.294 | 15 | threshold (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 16, 12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (193 and 569 ppm): an eclipsing binary at 175.6226 d?) |
| 35.71208 d | 176.9 | 3.41 | 7.053 | 37 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-82 b, Kepler-82 c, Kepler-82 d, Kepler-82 e subtracted; 1,435,552 points over 5594.69 d, white noise 1812 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.07074 d | 656.5 | 0.873 | 9.228 | 15 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 19, 12.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.4σ (900 and 409 ppm): an eclipsing binary at 152.1415 d?) |
| 99.47376 d | 727.7 | 0.957 | 8.869 | 11 | candidate (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 26.2) |
| 32.50795 d | 375.9 | 0.867 | 7.606 | 34 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 44, 14.2σ; another planet's transit or a gap's edge?)) |
| 87.81131 d | 389.4 | 2.03 | 7.487 | 17 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 16, 13.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (199 and 563 ppm): an eclipsing binary at 175.6226 d?) |
| 35.71336 d | 162.1 | 4.01 | 7.074 | 42 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

