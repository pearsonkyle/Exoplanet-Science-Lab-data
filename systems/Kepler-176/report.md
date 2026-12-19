# Kepler-176

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271159950 | 4 | 2 min | 74,540 | 2460313 to 2460559 |
| Kepler | kplr008037145 | 31 | 29 min, 59 s | 1,038,130 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 16.03 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-176 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 227 | folded (SNR 22.2) | — | 0.01528 +0.00051 −0.00057 | 88.60 +0.55 −0.37 | 0.391 +0.090 −0.145 | 15.94 +0.62 −0.52 | 2.437 +0.062 −0.067 | 233 +16 −17 | ok, 114 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 248 transits folded at one period: T0 2455677.67321 ± 0.00209, P 5.4331234 ± 0.0000276 d, 217 ppm in the fold.

Kepler fit: 114 of 227 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.618 +0.194 −0.247 g/cm³, every a/R★ from it): Rp/R★ 0.01472 +0.00201 −0.00211, i 87.76 +0.84 −0.56°, b 0.626 +0.141 −0.236, a/R★ 15.99 +0.39 −0.52.

**Velocities:** no useful velocities.

![Kepler-176 b folded, Kepler](figures/Kepler-176_b_kepler_fold.svg)

## Kepler-176 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.93) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | 85 | 8.68 | 0.02773 +0.00034 −0.00035 | 89.38 +0.33 −0.23 | 0.303 +0.099 −0.156 | 28.23 +1.02 −1.07 | 3.389 +0.026 −0.022 | 769 +19 −19 | ok, 85 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.93; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 46 windows (the model integrates over the longer exposure).

**All missions on one line:** 85 times over 3.9 yr; T0 2455730.604590 ± 0.001350, P 12.75927422 ± 4.3e-5 d; χ²ᵣ 5.27, scatter 17.72 min (median error 8.68 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1426.2 d, half-amplitude 21.58 ± 1.55 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.81e-23 (near the sampling: an alias is possible).

![O − C of Kepler-176 c](figures/Kepler-176_c_oc.svg)

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.618 +0.194 −0.247 g/cm³, every a/R★ from it): Rp/R★ 0.02747 +0.00052 −0.00057, i 89.55 +0.29 −0.28°, b 0.220 +0.126 −0.142, a/R★ 28.24 +0.68 −0.92.

**Velocities:** no useful velocities.

![Kepler-176 c folded, Kepler](figures/Kepler-176_c_kepler_fold.svg)

## Kepler-176 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 29.3) | — | 0.02652 +0.00072 −0.00075 | 89.01 +0.07 −0.06 | 0.771 +0.029 −0.033 | 44.45 +1.64 −1.43 | 2.993 +0.124 −0.120 | 703 +39 −39 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455690.51525 ± 0.00241, P 25.7527236 ± 0.000151 d, 571 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.618 +0.194 −0.247 g/cm³, every a/R★ from it): Rp/R★ 0.02570 +0.00096 −0.00095, i 89.02 +0.06 −0.06°, b 0.774 +0.032 −0.039, a/R★ 45.11 +1.09 −1.46.

**Velocities:** no useful velocities.

![Kepler-176 d folded, Kepler](figures/Kepler-176_d_kepler_fold.svg)

## Kepler-176 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.17) | — | — | — | — | — | — | — | not run |
| Kepler | 26 | folded (SNR 8.91) | — | 0.01341 +0.00085 −0.00087 | 89.58 +0.11 −0.09 | 0.518 +0.095 −0.120 | 70.88 +2.77 −2.54 | 4.807 +0.246 −0.310 | 180 +23 −23 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455670.45662 ± 0.00579, P 51.1664264 ± 0.000719 d, 167 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 15 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.618 +0.194 −0.247 g/cm³, every a/R★ from it): Rp/R★ 0.01187 +0.00138 −0.00154, i 89.59 +0.22 −0.15°, b 0.503 +0.180 −0.267, a/R★ 71.28 +1.73 −2.31.

**Velocities:** no useful velocities.

![Kepler-176 e folded, Kepler](figures/Kepler-176_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-176 b, Kepler-176 c, Kepler-176 d, Kepler-176 e subtracted; 74,214 points over 246.344 d, white noise 14750 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.800464 d | 5932 | 0.698 | 5.389 | 14 | unstable |
| 0.6760085 d | 1200 | 1.51 | 5.364 | 153 | candidate |
| 1.278832 d | 2718 | 0.547 | 5.324 | 82 | candidate |
| 2.027842 d | 1725 | 2.34 | 5.315 | 50 | alias |
| 1.927988 d | 4116 | 0.362 | 5.199 | 52 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-176 b, Kepler-176 c, Kepler-176 d, Kepler-176 e subtracted; 1,035,461 points over 1426.42 d, white noise 1187 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.68863 d | 374.5 | 1.94 | 7.734 | 11 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 9, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.1σ (566 and 163 ppm): an eclipsing binary at 189.3773 d?) |
| 99.77252 d | 155.1 | 7.28 | 7.308 | 13 | threshold (odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (90 and 244 ppm): an eclipsing binary at 199.5450 d?) |
| 92.31246 d | 207 | 4.25 | 7.15 | 14 | threshold |
| 4.342144 d | 90.02 | 0.756 | 5.984 | 158 | unstable (one transit deviates (epoch 201, 12.1σ; another planet's transit or a gap's edge?)) |
| 4.571492 d | 75.98 | 0.989 | 5.671 | 155 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-176 b, Kepler-176 c, Kepler-176 d, Kepler-176 e subtracted; 1,110,154 points over 5594.69 d, white noise 1189 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.68825 d | 388.5 | 1.79 | 7.762 | 11 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 9, 7.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (595 and 163 ppm): an eclipsing binary at 189.3765 d?) |
| 99.77373 d | 154 | 7.3 | 7.334 | 15 | alias (odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (88 and 239 ppm): an eclipsing binary at 199.5475 d?) |
| 92.31148 d | 213.7 | 4.02 | 7.282 | 14 | candidate (one transit deviates (epoch 10, 4.7σ; another planet's transit or a gap's edge?)) |
| 49.04618 d | 250.9 | 1.57 | 7.003 | 25 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 17, 9.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.5σ (389 and 135 ppm): an eclipsing binary at 98.0924 d?) |
| 55.20452 d | 314.5 | 1.14 | 6.862 | 18 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 15, 9.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

