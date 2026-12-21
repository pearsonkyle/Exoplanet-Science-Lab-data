# Kepler-57

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270615136 | 4 | 2 min | 73,675 | 2460313 to 2460559 |
| Kepler | kplr008564587 | 30 | 29 min, 59 s | 969,928 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 17.23 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 7.725 d in 1 of 10 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-57 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 4.01) | — | — | — | — | — | — | — | not run |
| Kepler | 207 | folded (SNR 48) | — | 0.03523 +0.00119 −0.00128 | 86.56 +0.17 −0.17 | 0.930 +0.009 −0.010 | 15.52 +0.66 −0.62 | 1.284 +0.036 −0.036 | 1241 +85 −88 | ok, 207 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 227 transits folded at one period: T0 2455693.45568 ± 0.000908, P 5.7293331 ± 0.0000124 d, 741 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 110 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.229 +0.290 −0.261 g/cm³, every a/R★ from it): Rp/R★ 0.03583 +0.00113 −0.00106, i 86.62 +0.16 −0.17°, b 0.925 +0.009 −0.008, a/R★ 15.70 +0.65 −0.64.

**Velocities:** no velocities.

![Kepler-57 b folded, Kepler](figures/Kepler-57_b_kepler_fold.svg)

## Kepler-57 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.98) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 23.9) | — | 0.02269 +0.00097 −0.00095 | 88.11 +0.13 −0.12 | 0.830 +0.027 −0.033 | 25.13 +0.96 −0.95 | 2.117 +0.120 −0.121 | 515 +45 −42 | ok, 105 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.98; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 113 transits folded at one period: T0 2455698.36571 ± 0.00148, P 11.6090440 ± 0.0000409 d, 411 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 56 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 2.229 +0.290 −0.261 g/cm³, every a/R★ from it): Rp/R★ 0.02270 +0.00102 −0.00094, i 88.11 +0.12 −0.13°, b 0.828 +0.026 −0.031, a/R★ 25.14 +1.04 −1.02.

**Velocities:** no velocities.

![Kepler-57 c folded, Kepler](figures/Kepler-57_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-57 b, Kepler-57 c subtracted; 73,304 points over 246.344 d, white noise 18610 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5907668 d | 1744 | 1.56 | 7.222 | 177 | threshold |
| 4.534212 d | 7585 | 0.464 | 6.342 | 24 | candidate |
| 1.377051 d | 2701 | 1.12 | 6.177 | 75 | candidate |
| 0.9856351 d | 2161 | 1.24 | 6.107 | 104 | candidate |
| 14.58826 d | 13390 | 0.514 | 5.843 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-57 b, Kepler-57 c subtracted; 967,324 points over 1459.46 d, white noise 1318 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.80028 d | 134.8 | 1.92 | 5.984 | 53 | alias (inconsistent depths: χ²/dof 2.1) |
| 1.513525 d | 68.81 | 0.46 | 5.886 | 424 | candidate |
| 0.6122611 d | 48.36 | 0.339 | 5.627 | 1049 | alias (inconsistent depths: χ²/dof 1.3) |
| 1.224164 d | 59.65 | 0.437 | 5.574 | 529 | candidate (inconsistent depths: χ²/dof 1.3) |
| 4.245512 d | 75.56 | 0.926 | 5.473 | 152 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-57 b, Kepler-57 c subtracted; 1,041,095 points over 5594.69 d, white noise 1327 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.80016 d | 142.2 | 1.93 | 6.44 | 57 | alias (inconsistent depths: χ²/dof 2.4) |
| 11.40011 d | 100 | 1.93 | 6.396 | 114 | residue (inconsistent depths: χ²/dof 1.7) |
| 30.93848 d | 166.2 | 2.1 | 6.222 | 37 | candidate |
| 28.14594 d | 147 | 1.74 | 5.544 | 43 | alias |
| 0.5675921 d | 17.43 | 2.26 | 5.405 | 2306 | alias (inconsistent depths: χ²/dof 1.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

