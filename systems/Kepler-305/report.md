# Kepler-305

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171879024 | 4 | 2 min | 74,113 | 2460313 to 2460559 |
| Kepler | kplr005219234 | 24 | 29 min, 59 s | 670,535 | 2455185 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 64.45 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 2.344 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 8.599 mmag (an upper bound).

## Kepler-305 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 190 | folded (SNR 43.4) | — | 0.03229 +0.00066 −0.00064 | 88.98 +0.66 −0.63 | 0.269 +0.147 −0.172 | 15.04 +0.51 −0.73 | 2.773 +0.047 −0.038 | 1042 +43 −41 | ok, 189 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 207 transits folded at one period: T0 2455803.63362 ± 0.00234, P 5.4871032 ± 0.000036 d, 1080 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 81 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.168 +0.295 −0.262 g/cm³, every a/R★ from it): Rp/R★ 0.03070 +0.00111 −0.00105, i 89.17 +0.54 −0.65°, b 0.218 +0.161 −0.142, a/R★ 15.11 +0.66 −0.64.

**Velocities:** no velocities.

![Kepler-305 b folded, Kepler](figures/Kepler-305_b_kepler_fold.svg)

## Kepler-305 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.48) | — | — | — | — | — | — | — | not run |
| Kepler | 126 | folded (SNR 27.5) | — | 0.02835 +0.00085 −0.00078 | 89.01 +0.57 −0.51 | 0.357 +0.148 −0.199 | 20.49 +1.10 −1.33 | 2.971 +0.065 −0.062 | 804 +49 −44 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.48; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 137 transits folded at one period: T0 2455806.16113 ± 0.00251, P 8.2909155 ± 0.0000582 d, 796 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 55 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.168 +0.295 −0.262 g/cm³, every a/R★ from it): Rp/R★ 0.02668 +0.00236 −0.00224, i 88.55 +0.82 −0.49°, b 0.510 +0.157 −0.288, a/R★ 19.90 +0.86 −0.84.

**Velocities:** no velocities.

![Kepler-305 c folded, Kepler](figures/Kepler-305_c_kepler_fold.svg)

## Kepler-305 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.74) | — | — | — | — | — | — | — | not run |
| Kepler | 61 | folded (SNR 17.3) | — | 0.03172 +0.00135 −0.00128 | 88.54 +0.14 −0.14 | 0.810 +0.029 −0.035 | 31.77 +2.02 −1.79 | 2.578 +0.102 −0.099 | 1006 +87 −80 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 69 transits folded at one period: T0 2455811.74809 ± 0.00198, P 16.7385707 ± 0.0000926 d, 816 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.168 +0.295 −0.262 g/cm³, every a/R★ from it): Rp/R★ 0.02631 +0.00217 −0.00215, i 88.75 +0.23 −0.19°, b 0.695 +0.090 −0.125, a/R★ 31.79 +1.38 −1.34.

**Velocities:** no velocities.

![Kepler-305 d folded, Kepler](figures/Kepler-305_d_kepler_fold.svg)

## Kepler-305 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 2.77) | — | — | — | — | — | — | — | not run |
| Kepler | 332 | folded (SNR 18.5) | — | 0.01971 +0.00083 −0.00093 | 88.40 +1.03 −1.00 | 0.300 +0.162 −0.191 | 10.60 +0.48 −0.60 | 2.236 +0.091 −0.079 | 389 +34 −36 | ok, 164 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 351 transits folded at one period: T0 2455806.27216 ± 0.00186, P 3.2054143 ± 0.0000167 d, 383 ppm in the fold.

Kepler fit: 164 of 328 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 4 planets of the star in one fit** (Kepler; one stellar density, 2.168 +0.295 −0.262 g/cm³, every a/R★ from it): Rp/R★ 0.02105 +0.00350 −0.00338, i 86.61 +1.45 −0.91°, b 0.630 +0.154 −0.272, a/R★ 10.56 +0.46 −0.44.

**Velocities:** no velocities.

![Kepler-305 e folded, Kepler](figures/Kepler-305_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-305 b, Kepler-305 c, Kepler-305 d, Kepler-305 e subtracted; 73,788 points over 246.345 d, white noise 76270 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.64194 d | 52020 | 1.81 | 6.325 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.252285 d | 15550 | 0.432 | 6.308 | 81 | candidate |
| 8.582364 d | 27900 | 0.962 | 6.094 | 10 | unstable |
| 0.5987267 d | 5417 | 1.46 | 5.891 | 173 | candidate |
| 14.77989 d | 23360 | 2.31 | 5.768 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-305 b, Kepler-305 c, Kepler-305 d, Kepler-305 e subtracted; 668,842 points over 1238.55 d, white noise 2171 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.88804 d | 707.6 | 2.42 | 6.866 | 12 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 8, 7.6σ; another planet's transit or a gap's edge?)) |
| 16.80188 d | 406.3 | 1.2 | 6.367 | 42 | residue |
| 6.655261 d | 226.2 | 1.5 | 6.264 | 150 | alias |
| 4.463018 d | 173.9 | 1.42 | 5.748 | 215 | alias |
| 3.745915 d | 168.2 | 1.24 | 5.659 | 196 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-305 b, Kepler-305 c, Kepler-305 d, Kepler-305 e subtracted; 742,977 points over 5373.79 d, white noise 3527 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.88768 d | 709 | 2.36 | 6.785 | 13 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 8, 7.7σ; another planet's transit or a gap's edge?)) |
| 46.95446 d | 487.9 | 2.26 | 6.234 | 23 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 17, 8.4σ; another planet's transit or a gap's edge?)) |
| 68.38244 d | 437.2 | 3.04 | 5.869 | 20 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 12, 6.3σ; another planet's transit or a gap's edge?)) |
| 33.60481 d | 380.8 | 2.19 | 5.827 | 35 | alias |
| 71.70297 d | 377.2 | 4.8 | 5.553 | 15 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

