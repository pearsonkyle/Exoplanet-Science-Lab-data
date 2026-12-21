# Kepler-52

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399825554 | 10 | 2 min | 163,289 | 2459391 to 2460559 |
| Kepler | kplr011754553 | 23 | 29 min, 59 s | 707,833 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 17.46 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 8.481 mmag (an upper bound).

## Kepler-52 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 111 | folded (SNR 39.3) | — | 0.03110 +0.00081 −0.00076 | 88.51 +0.23 −0.23 | 0.567 +0.058 −0.068 | 21.80 +1.00 −1.05 | 2.383 +0.051 −0.059 | 967 +51 −47 | ok, 111 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 122 transits folded at one period: T0 2455694.71190 ± 0.00198, P 7.8774264 ± 0.000037 d, 907 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 60 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.462 +0.613 −0.471 g/cm³, every a/R★ from it): Rp/R★ 0.03144 +0.00109 −0.00115, i 88.49 +0.27 −0.24°, b 0.594 +0.066 −0.082, a/R★ 22.48 +1.26 −1.07.

**Velocities:** no velocities.

![Kepler-52 b folded, Kepler](figures/Kepler-52_b_kepler_fold.svg)

## Kepler-52 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.09) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 29.3) | — | 0.02966 +0.00070 −0.00072 | 89.14 +0.15 −0.16 | 0.547 +0.071 −0.076 | 36.20 +1.71 −1.78 | 3.016 +0.057 −0.054 | 880 +42 −42 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.09; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 59 transits folded at one period: T0 2455693.89335 ± 0.00255, P 16.3848431 ± 0.0000992 d, 792 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 30 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.462 +0.613 −0.471 g/cm³, every a/R★ from it): Rp/R★ 0.02893 +0.00098 −0.00110, i 89.21 +0.21 −0.17°, b 0.503 +0.080 −0.117, a/R★ 36.63 +2.05 −1.74.

**Velocities:** no velocities.

![Kepler-52 c folded, Kepler](figures/Kepler-52_c_kepler_fold.svg)

## Kepler-52 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.13) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 20.4) | — | 0.02727 +0.00081 −0.00082 | 89.48 +0.10 −0.08 | 0.558 +0.063 −0.084 | 61.67 +3.15 −2.73 | 3.897 +0.080 −0.096 | 743 +45 −44 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455677.06008 ± 0.00341, P 36.4453096 ± 0.000295 d, 707 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 3.462 +0.613 −0.471 g/cm³, every a/R★ from it): Rp/R★ 0.02691 +0.00085 −0.00092, i 89.52 +0.10 −0.10°, b 0.523 +0.075 −0.089, a/R★ 62.41 +3.49 −2.97.

**Velocities:** no velocities.

![Kepler-52 d folded, Kepler](figures/Kepler-52_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-52 b, Kepler-52 c, Kepler-52 d subtracted; 162,469 points over 1168.55 d, white noise 16370 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.55102 d | 7935 | 5.32 | 7.432 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 80.32584 d | 5831 | 5.8 | 6.679 | 3 | alias (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 5, -2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ) |
| 68.66046 d | 5295 | 4.5 | 6.581 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 54.8344 d | 10400 | 1.17 | 6.575 | 4 | alias |
| 83.13935 d | 6696 | 5.27 | 6.559 | 2 | alias (single event: one transit carries 81% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-52 b, Kepler-52 c, Kepler-52 d subtracted; 706,138 points over 1459.46 d, white noise 2057 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.06617 d | 636.4 | 0.882 | 6.173 | 9 | candidate |
| 45.62935 d | 458.6 | 1.27 | 5.855 | 14 | unstable (single event: one transit carries 60% of the SNR²) |
| 11.94302 d | 131.2 | 3.13 | 5.759 | 74 | alias (inconsistent depths: χ²/dof 2.0) |
| 23.65345 d | 130.1 | 5.55 | 5.743 | 39 | residue (inconsistent depths: χ²/dof 3.1) |
| 67.96188 d | 216.2 | 6.07 | 5.724 | 13 | alias (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 5, 5.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-52 b, Kepler-52 c, Kepler-52 d subtracted; 868,895 points over 5594.69 d, white noise 2305 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.06731 d | 198.8 | 7.72 | 6.454 | 19 | alias (inconsistent depths: χ²/dof 5.0) |
| 67.96135 d | 223.3 | 6.07 | 5.905 | 16 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 5, 5.4σ; another planet's transit or a gap's edge?)) |
| 70.98605 d | 262.2 | 4.13 | 5.748 | 17 | alias |
| 54.58928 d | 439 | 1.47 | 5.699 | 18 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 14, 6.8σ; another planet's transit or a gap's edge?)) |
| 48.07596 d | 208.1 | 4.58 | 5.694 | 22 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

