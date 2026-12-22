# Kepler-244

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158426969 | 2 | 2 min | 30,168 | 2460480 to 2460533 |
| Kepler | kplr006849310 | 24 | 29 min, 59 s | 683,975 | 2455003 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 2 sectors; 5-95 % range 56.83 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 3.079 mmag (an upper bound).

## Kepler-244 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.76) | — | — | — | — | — | — | — | not run |
| Kepler | 242 | folded (SNR 68.5) | — | 0.03044 +0.00050 −0.00051 | 89.20 +0.55 −0.71 | 0.166 +0.137 −0.114 | 11.87 +0.22 −0.34 | 2.814 +0.031 −0.031 | 926 +31 −31 | ok, 121 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 266 transits folded at one period: T0 2455713.70925 ± 0.00237, P 4.3117805 ± 0.000025 d, 939 ppm in the fold.

Kepler fit: 121 of 241 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.730 +0.137 −0.141 g/cm³, every a/R★ from it): Rp/R★ 0.02957 +0.00091 −0.00086, i 89.29 +0.46 −0.70°, b 0.147 +0.138 −0.096, a/R★ 11.94 +0.31 −0.33.

**Velocities:** no velocities.

![Kepler-244 b folded, Kepler](figures/Kepler-244_b_kepler_fold.svg)

## Kepler-244 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.85) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 19.3) | — | 0.02775 +0.00136 −0.00138 | 87.49 +0.13 −0.13 | 0.908 +0.013 −0.014 | 20.75 +0.86 −0.87 | 1.728 +0.079 −0.061 | 770 +77 −75 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 118 transits folded at one period: T0 2455713.05919 ± 0.00139, P 9.7674166 ± 0.0000332 d, 508 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 47 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.730 +0.137 −0.141 g/cm³, every a/R★ from it): Rp/R★ 0.02618 +0.00147 −0.00137, i 87.50 +0.09 −0.10°, b 0.900 +0.013 −0.015, a/R★ 20.59 +0.53 −0.58.

**Velocities:** no velocities.

![Kepler-244 c folded, Kepler](figures/Kepler-244_c_kepler_fold.svg)

## Kepler-244 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.7) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 25.9) | — | 0.02390 +0.00064 −0.00056 | 89.61 +0.24 −0.27 | 0.231 +0.147 −0.143 | 33.60 +0.97 −1.33 | 4.531 +0.091 −0.117 | 571 +31 −27 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.7; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 60 transits folded at one period: T0 2455722.85338 ± 0.00371, P 20.0505142 ± 0.000182 d, 594 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 24 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.730 +0.137 −0.141 g/cm³, every a/R★ from it): Rp/R★ 0.02383 +0.00087 −0.00082, i 89.51 +0.27 −0.21°, b 0.286 +0.112 −0.160, a/R★ 33.25 +0.86 −0.93.

**Velocities:** no velocities.

![Kepler-244 d folded, Kepler](figures/Kepler-244_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-244 b, Kepler-244 c, Kepler-244 d subtracted; 29,964 points over 53.2489 d, white noise 37580 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.3215 d | 14890 | 5.43 | 6.713 | 3 | residue (single event: one transit carries 58% of the SNR²) |
| 4.613011 d | 6537 | 4.5 | 5.573 | 11 | unstable |
| 1.840537 d | 6138 | 2.33 | 5.508 | 22 | candidate (one transit deviates (epoch 6, 3.0σ; another planet's transit or a gap's edge?)) |
| 4.901988 d | 9615 | 1.84 | 5.491 | 11 | alias |
| 5.191644 d | 18370 | 0.648 | 5.429 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-244 b, Kepler-244 c, Kepler-244 d subtracted; 682,119 points over 1421.21 d, white noise 492.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.95346 d | 469.1 | 1.44 | 6.922 | 18 | candidate |
| 79.01997 d | 445.2 | 1.81 | 6.454 | 14 | candidate |
| 4.463182 d | 162.9 | 0.668 | 5.816 | 98 | unstable (one transit deviates (epoch 243, 4.5σ; another planet's transit or a gap's edge?)) |
| 3.063425 d | 143.5 | 0.542 | 5.644 | 149 | alias |
| 3.431011 d | 140 | 0.638 | 5.568 | 129 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-244 b, Kepler-244 c, Kepler-244 d subtracted; 712,356 points over 5530.37 d, white noise 1351 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.01999 d | 430 | 1.97 | 6.532 | 15 | candidate |
| 82.34007 d | 489.6 | 1.77 | 6.142 | 11 | candidate |
| 75.35633 d | 368.1 | 1.94 | 5.368 | 14 | candidate |
| 60.1513 d | 222.9 | 3.78 | 5.232 | 19 | residue |
| 43.07236 d | 327.8 | 1.31 | 5.19 | 21 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

