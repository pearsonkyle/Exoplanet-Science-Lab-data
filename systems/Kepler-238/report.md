# Kepler-238

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121460918 | 4 | 2 min | 69,570 | 2460313 to 2460533 |
| Kepler | kplr005436502 | 29 | 29 min, 59 s | 810,953 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 25.38 ppt. ZTF r: 4.294 d in 1 of 2 seasons (not reliable), rms beyond its errors 5.579 mmag (an upper bound).

## Kepler-238 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 598 | folded (SNR 16.8) | — | 0.00970 +0.00066 −0.00071 | 86.46 +2.51 −2.38 | 0.271 +0.170 −0.191 | 4.35 +0.19 −0.18 | 3.568 +0.169 −0.177 | 94 +13 −13 | ok, 119 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 643 transits folded at one period: T0 2455694.77501 ± 0.00292, P 2.0908041 ± 0.0000145 d, 99.3 ppm in the fold.

Kepler fit: 119 of 592 windows fitted (one in 5), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.370 +0.033 −0.041 g/cm³, every a/R★ from it): Rp/R★ 0.01128 +0.00221 −0.00264, i 84.65 +3.74 −3.92°, b 0.405 +0.301 −0.282, a/R★ 4.40 +0.13 −0.17.

**Velocities:** no velocities.

![Kepler-238 b folded, Kepler](figures/Kepler-238_b_kepler_fold.svg)

## Kepler-238 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 5.02) | — | — | — | — | — | — | — | not run |
| Kepler | 204 | folded (SNR 27.4) | — | 0.01627 +0.00056 −0.00060 | 87.53 +1.16 −0.90 | 0.395 +0.117 −0.177 | 9.10 +0.46 −0.47 | 4.810 +0.181 −0.107 | 265 +19 −19 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 220 transits folded at one period: T0 2455694.17771 ± 0.0045, P 6.1556171 ± 0.0000658 d, 222 ppm in the fold.

Kepler fit: 68 of 204 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.370 +0.033 −0.041 g/cm³, every a/R★ from it): Rp/R★ 0.01672 +0.00145 −0.00143, i 88.56 +0.98 −1.21°, b 0.229 +0.187 −0.156, a/R★ 9.05 +0.26 −0.34.

**Velocities:** no velocities.

![Kepler-238 c folded, Kepler](figures/Kepler-238_c_kepler_fold.svg)

## Kepler-238 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.52) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 35.4) | — | 0.01944 +0.00054 −0.00049 | 88.91 +0.71 −0.63 | 0.287 +0.143 −0.182 | 15.09 +0.58 −0.70 | 6.526 +0.138 −0.140 | 378 +21 −19 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455687.93053 ± 0.0059, P 13.2335336 ± 0.000185 d, 359 ppm in the fold.

Kepler fit: 47 of 94 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.370 +0.033 −0.041 g/cm³, every a/R★ from it): Rp/R★ 0.01944 +0.00120 −0.00120, i 88.87 +0.73 −0.64°, b 0.296 +0.158 −0.190, a/R★ 15.07 +0.43 −0.57.

**Velocities:** no velocities.

![Kepler-238 d folded, Kepler](figures/Kepler-238_d_kepler_fold.svg)

## Kepler-238 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.88) | — | — | — | — | — | — | — | not run |
| Kepler | 54 | 54 | 3.31 | 0.05312 +0.00049 −0.00039 | 89.30 +0.34 −0.28 | 0.273 +0.098 −0.130 | 22.42 +0.64 −0.75 | 8.201 +0.034 −0.031 | 2821 +52 −41 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.88; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 22 windows (the model integrates over the longer exposure).

**All missions on one line:** 54 times over 4.0 yr; T0 2455737.640677 ± 0.000470, P 23.65365343 ± 2.5e-5 d; χ²ᵣ 2.33, scatter 4.685 min (median error 3.31 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 4564 ± 4520 ms/yr (ΔBIC 1.612).

![O − C of Kepler-238 e](figures/Kepler-238_e_oc.svg)

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.370 +0.033 −0.041 g/cm³, every a/R★ from it): Rp/R★ 0.05270 +0.00057 −0.00051, i 89.25 +0.32 −0.30°, b 0.293 +0.100 −0.119, a/R★ 22.20 +0.64 −0.84.

**Velocities:** no velocities.

![Kepler-238 e folded, Kepler](figures/Kepler-238_e_kepler_fold.svg)

## Kepler-238 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.9) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 16.7) | — | 0.01880 +0.00072 −0.00066 | 88.84 +0.12 −0.11 | 0.743 +0.032 −0.044 | 36.71 +1.98 −1.84 | 7.336 +0.210 −0.217 | 354 +27 −24 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.9; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455717.75640 ± 0.00636, P 50.4469497 ± 0.000762 d, 307 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 11 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 0.370 +0.033 −0.041 g/cm³, every a/R★ from it): Rp/R★ 0.01846 +0.00119 −0.00120, i 88.80 +0.07 −0.09°, b 0.772 +0.036 −0.040, a/R★ 36.78 +1.05 −1.39.

**Velocities:** no velocities.

![Kepler-238 f folded, Kepler](figures/Kepler-238_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-238 b, Kepler-238 c, Kepler-238 d, Kepler-238 e, Kepler-238 f subtracted; 69,166 points over 220.275 d, white noise 24640 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.272466 d | 5312 | 0.935 | 6.482 | 42 | residue |
| 27.5818 d | 9291 | 4.22 | 6.424 | 4 | alias |
| 4.222859 d | 5016 | 1.07 | 5.157 | 24 | alias |
| 0.7043021 d | 1095 | 4.55 | 4.961 | 142 | alias |
| 4.372589 d | 5698 | 0.844 | 4.96 | 22 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-238 b, Kepler-238 c, Kepler-238 d, Kepler-238 e, Kepler-238 f subtracted; 808,783 points over 1459.46 d, white noise 364.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.35939 d | 294.3 | 2.5 | 7.41 | 18 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, 16.2σ; another planet's transit or a gap's edge?)) |
| 33.68871 d | 206.5 | 2.31 | 7.339 | 37 | threshold (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 28, 10.8σ; another planet's transit or a gap's edge?)) |
| 81.92113 d | 219.8 | 4.86 | 7.32 | 16 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 11, 9.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (327 and 136 ppm): an eclipsing binary at 163.8423 d?) |
| 24.69845 d | 211.3 | 1.63 | 7.076 | 47 | residue (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 59, 11.8σ; another planet's transit or a gap's edge?)) |
| 55.23508 d | 192.9 | 3.63 | 6.477 | 22 | alias (one transit deviates (epoch 15, 5.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-238 b, Kepler-238 c, Kepler-238 d, Kepler-238 e, Kepler-238 f subtracted; 878,372 points over 5568.63 d, white noise 1599 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.35918 d | 300.8 | 2.5 | 7.593 | 20 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 20, 17.4σ; another planet's transit or a gap's edge?)) |
| 81.91718 d | 192.6 | 6.21 | 7.402 | 18 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 11, 8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (282 and 120 ppm): an eclipsing binary at 163.8344 d?) |
| 96.0371 d | 216.9 | 5.55 | 7.141 | 14 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 10, 9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (122 and 305 ppm): an eclipsing binary at 192.0742 d?) |
| 82.86389 d | 144 | 9.86 | 6.702 | 16 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 9.6; odd/even depths differ by 5.9σ; odd/even depths differ by 5.4σ (274 and 42 ppm): an eclipsing binary at 165.7278 d?) |
| 55.24236 d | 138 | 6.16 | 6.398 | 25 | alias (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 7.1) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

