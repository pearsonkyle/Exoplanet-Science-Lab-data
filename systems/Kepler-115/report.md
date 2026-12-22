# Kepler-115

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273383120 | 9 | 30 min, 10 min, 2 min | 84,829 | 2458683 to 2460559 |
| Kepler | kplr008972058 | 25 | 29 min, 59 s | 600,877 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 6.346 ppt. ZTF g: no period in 17 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-115 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 95 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |
| Kepler | 497 | folded (SNR 17.2) | — | 0.00914 +0.00062 −0.00054 | 82.64 +0.44 −0.39 | 0.877 +0.022 −0.026 | 6.83 +0.28 −0.24 | 1.355 +0.100 −0.099 | 84 +12 −10 | ok, 253 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 553 transits folded at one period: T0 2455688.82347 ± 0.00128, P 2.4036419 ± 0.00000725 d, 70 ppm in the fold.

Kepler fit: 253 of 506 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.069 +0.080 −0.100 g/cm³, every a/R★ from it): Rp/R★ 0.00900 +0.00112 −0.00114, i 82.78 +0.59 −0.48°, b 0.867 +0.043 −0.069, a/R★ 6.88 +0.17 −0.22.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 6422 m/s, mass < 44.56 M Jup (95%), e held.

![Kepler-115 b folded, Kepler](figures/Kepler-115_b_kepler_fold.svg)

## Kepler-115 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | part by part | — | 0.04444 +0.00206 −0.00190 | 88.80 +0.60 −0.45 | 0.355 +0.118 −0.170 | 17.00 +0.58 −0.60 | 4.115 +0.124 −0.141 | 1975 +187 −166 | ok, 26 windows |
| Kepler | 133 | 123 | 9.49 | 0.01958 +0.00027 −0.00029 | 89.29 +0.46 −0.45 | 0.203 +0.121 −0.129 | 16.49 +0.36 −0.51 | 4.151 +0.055 −0.039 | 383 +11 −11 | ok, 62 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458727.61585 ± null, P 9.3151006 ± 0.00222 d, 1250 ppm in the fold.

Kepler fit: 62 of 123 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 123 times over 4.0 yr; T0 2455689.010634 ± 0.000553, P 8.99088972 ± 1.3e-5 d; χ²ᵣ 0.8413, scatter 10.3 min (median error 9.49 min). No flag.

No period stands out in the O − C.

Period change (not significant): -597.5 ± 2210 ms/yr (ΔBIC 4.739).

![O − C of Kepler-115 c](figures/Kepler-115_c_oc.svg)

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.069 +0.080 −0.100 g/cm³, every a/R★ from it): Rp/R★ 0.01967 +0.00041 −0.00048, i 89.24 +0.49 −0.46°, b 0.221 +0.123 −0.141, a/R★ 16.59 +0.41 −0.53.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 7269 m/s, mass < 80.63 M Jup (95%), e held.

![Kepler-115 c folded, TESS](figures/Kepler-115_c_tess_fold.svg)

![Kepler-115 c folded, Kepler](figures/Kepler-115_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-115 b, Kepler-115 c subtracted; 84,326 points over 1874.38 d, white noise 4452 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.20688 d | 194000 | 0.326 | 55.05 | 0 | residue (0 transits with data) |
| 92.72712 d | 187000 | 0.326 | 54.23 | 0 | residue (0 transits with data) |
| 61.81808 d | 187000 | 0.326 | 54.23 | 0 | residue (0 transits with data) |
| 97.96719 d | 106800 | 0.326 | 42.52 | 0 | residue (0 transits with data) |
| 79.15618 d | 102900 | 0.326 | 41.67 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-115 b, Kepler-115 c subtracted; 599,435 points over 1470.42 d, white noise 150.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.148311 d | 38.42 | 0.577 | 6.249 | 180 | alias |
| 2.173888 d | 31.5 | 0.828 | 6.164 | 177 | alias |
| 46.32747 d | 65.98 | 3.88 | 6.071 | 27 | alias |
| 1.400358 d | 27.69 | 0.625 | 5.816 | 269 | alias (one transit deviates (epoch 313, 4.2σ; another planet's transit or a gap's edge?)) |
| 1.587078 d | 24.54 | 0.777 | 5.391 | 240 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-115 b, Kepler-115 c subtracted; 602,231 points over 5599.93 d, white noise 161 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.91931 d | 82.07 | 5.5 | 7.677 | 23 | alias (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 16, 6.9σ; another planet's transit or a gap's edge?)) |
| 58.21817 d | 87.96 | 2.93 | 5.935 | 23 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 4, 5.9σ; another planet's transit or a gap's edge?)) |
| 58.81074 d | 86.65 | 2.71 | 5.094 | 20 | alias |
| 47.94663 d | 84.05 | 2.13 | 5.092 | 27 | alias |
| 60.08225 d | 97.38 | 1.66 | 4.931 | 22 | candidate |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

