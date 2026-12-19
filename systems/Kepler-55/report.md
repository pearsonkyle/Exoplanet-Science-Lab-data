# Kepler-55

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164884002 | 5 | 2 min | 82,781 | 2460313 to 2460559 |
| Kepler | kplr008150320 | 37 | 29 min, 59 s | 1,289,812 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 5 sectors; 5-95 % range 31.22 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 8.879 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 6.253 mmag (an upper bound).

## Kepler-55 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.18) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 17.5) | — | 0.02992 +0.00229 −0.00114 | 89.21 +0.08 −0.09 | 0.767 +0.071 −0.056 | 56.09 +3.54 −3.12 | 2.640 +0.192 −0.394 | 895 +142 −67 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455682.69303 ± 0.00199, P 27.9734223 ± 0.000132 d, 775 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 34 windows (the model integrates over the longer exposure).

Kepler fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.323 +0.655 −0.636 g/cm³, every a/R★ from it): Rp/R★ 0.02906 +0.00084 −0.00051, i 89.28 +0.07 −0.08°, b 0.707 +0.043 −0.046, a/R★ 56.34 +2.71 −2.91.

**Velocities:** no velocities.

![Kepler-55 b folded, Kepler](figures/Kepler-55_b_kepler_fold.svg)

## Kepler-55 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.72) | — | — | — | — | — | — | — | not run |
| Kepler | 29 | folded (SNR 14.6) | — | 0.02423 +0.00116 −0.00106 | 89.70 +0.17 −0.13 | 0.404 +0.141 −0.220 | 76.13 +4.39 −4.73 | 3.970 +0.172 −0.201 | 587 +58 −50 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455688.42851 ± 0.00385, P 42.1109719 ± 0.000385 d, 582 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 21 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.323 +0.655 −0.636 g/cm³, every a/R★ from it): Rp/R★ 0.02580 +0.00312 −0.00279, i 89.52 +0.22 −0.13°, b 0.612 +0.158 −0.270, a/R★ 74.00 +3.56 −3.82.

**Velocities:** no velocities.

![Kepler-55 c folded, Kepler](figures/Kepler-55_c_kepler_fold.svg)

## Kepler-55 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 566 | folded (SNR 32.6) | — | 0.02160 +0.00079 −0.00077 | 89.15 +0.60 −0.82 | 0.146 +0.141 −0.104 | 9.88 +0.39 −0.39 | 1.719 +0.062 −0.069 | 467 +35 −33 | ok, 142 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 618 transits folded at one period: T0 2455695.23083 ± 0.00153, P 2.2111154 ± 0.00000802 d, 471 ppm in the fold.

Kepler fit: 142 of 566 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.323 +0.655 −0.636 g/cm³, every a/R★ from it): Rp/R★ 0.02084 +0.00304 −0.00301, i 87.75 +1.45 −1.39°, b 0.408 +0.244 −0.264, a/R★ 10.38 +0.50 −0.54.

**Velocities:** no velocities.

![Kepler-55 d folded, Kepler](figures/Kepler-55_d_kepler_fold.svg)

## Kepler-55 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.05) | — | — | — | — | — | — | — | not run |
| Kepler | 273 | folded (SNR 19.7) | — | 0.02060 +0.00081 −0.00078 | 89.50 +0.36 −0.54 | 0.141 +0.145 −0.101 | 16.04 +0.75 −0.74 | 2.204 +0.097 −0.098 | 425 +34 −31 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 296 transits folded at one period: T0 2455692.99650 ± 0.00198, P 4.6174730 ± 0.0000217 d, 357 ppm in the fold.

Kepler fit: 91 of 273 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.323 +0.655 −0.636 g/cm³, every a/R★ from it): Rp/R★ 0.01758 +0.00547 −0.00318, i 87.59 +1.62 −2.32°, b 0.714 +0.664 −0.475, a/R★ 16.95 +0.82 −0.88.

**Velocities:** no velocities.

![Kepler-55 e folded, Kepler](figures/Kepler-55_e_kepler_fold.svg)

## Kepler-55 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 0.92) | — | — | — | — | — | — | — | not run |
| Kepler | 122 | folded (SNR 13.6) | — | 0.02025 +0.00083 −0.00092 | 89.17 +0.41 −0.27 | 0.430 +0.115 −0.197 | 29.68 +1.76 −1.90 | 2.431 +0.091 −0.079 | 410 +34 −36 | ok, 121 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 135 transits folded at one period: T0 2455695.01506 ± 0.00207, P 10.1985024 ± 0.0000502 d, 364 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 5 planets of the star in one fit** (Kepler; one stellar density, 4.323 +0.655 −0.636 g/cm³, every a/R★ from it): Rp/R★ 0.02254 +0.00313 −0.00272, i 89.01 +0.64 −0.52°, b 0.493 +0.261 −0.314, a/R★ 28.75 +1.38 −1.49.

**Velocities:** no velocities.

![Kepler-55 f folded, Kepler](figures/Kepler-55_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-55 b, Kepler-55 c, Kepler-55 d, Kepler-55 e, Kepler-55 f subtracted; 82,342 points over 246.344 d, white noise 34010 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.67119 d | 29790 | 0.933 | 6.39 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 13.67517 d | 12540 | 0.984 | 5.426 | 8 | candidate |
| 1.875314 d | 4288 | 1.11 | 5.275 | 60 | candidate |
| 1.182809 d | 4141 | 0.712 | 5.246 | 98 | alias |
| 1.69052 d | 7956 | 0.238 | 4.822 | 68 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-55 b, Kepler-55 c, Kepler-55 d, Kepler-55 e, Kepler-55 f subtracted; 1,286,576 points over 1459.46 d, white noise 2522 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.14588 d | 385.4 | 3.65 | 8.884 | 29 | residue (inconsistent depths: χ²/dof 3.5) |
| 57.72594 d | 803.2 | 1.1 | 8.389 | 17 | threshold (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 18, 7.8σ; another planet's transit or a gap's edge?)) |
| 94.81922 d | 371.9 | 6.12 | 8.133 | 13 | threshold (inconsistent depths: χ²/dof 6.2) |
| 27.93549 d | 272.7 | 3.75 | 7.916 | 46 | residue (inconsistent depths: χ²/dof 4.3) |
| 47.41064 d | 295.6 | 4.86 | 7.631 | 25 | unstable (one transit deviates (epoch 5, 6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (410 and 175 ppm): an eclipsing binary at 94.8213 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-55 b, Kepler-55 c, Kepler-55 d, Kepler-55 e, Kepler-55 f subtracted; 1,369,563 points over 5594.69 d, white noise 2569 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.14888 d | 338 | 4.68 | 9.212 | 33 | residue (inconsistent depths: χ²/dof 3.9) |
| 57.72608 d | 774.5 | 1.19 | 8.677 | 17 | threshold (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 18, 7.9σ; another planet's transit or a gap's edge?)) |
| 27.93548 d | 274.8 | 3.75 | 8.177 | 50 | residue (inconsistent depths: χ²/dof 4.3) |
| 94.82092 d | 379.8 | 5.63 | 7.873 | 15 | alias (inconsistent depths: χ²/dof 5.4) |
| 47.4109 d | 283.6 | 5.07 | 7.596 | 28 | alias (inconsistent depths: χ²/dof 3.5; odd/even depths differ by 3.0σ; odd/even depths differ by 3.0σ (394 and 169 ppm): an eclipsing binary at 94.8218 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

