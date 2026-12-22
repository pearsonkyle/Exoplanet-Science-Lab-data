# Kepler-276

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138213510 | 3 | 2 min | 55,331 | 2460313 to 2460559 |
| Kepler | kplr003962243 | 25 | 29 min, 59 s | 677,777 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 3 sectors; 5-95 % range 45.27 ppt. ZTF g: 4.335 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-276 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.17) | — | — | — | — | — | — | — | not run |
| Kepler | 73 | folded (SNR 18.5) | — | 0.02314 +0.00067 −0.00071 | 88.84 +0.23 −0.20 | 0.559 +0.065 −0.089 | 27.46 +1.47 −1.36 | 3.367 +0.097 −0.083 | 535 +32 −32 | ok, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.17; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 86 transits folded at one period: T0 2455696.45016 ± 0.00287, P 14.1284439 ± 0.0000961 d, 489 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.715 +0.200 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.02401 +0.00107 −0.00115, i 88.73 +0.21 −0.17°, b 0.583 +0.063 −0.086, a/R★ 26.26 +0.98 −0.88.

**Velocities:** no velocities.

![Kepler-276 b folded, Kepler](figures/Kepler-276_b_kepler_fold.svg)

## Kepler-276 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 19) | — | 0.02547 +0.00071 −0.00073 | 89.78 +0.15 −0.20 | 0.178 +0.150 −0.122 | 45.89 +1.71 −1.59 | 5.318 +0.174 −0.203 | 649 +37 −37 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455694.65861 ± 0.00443, P 31.8844846 ± 0.000335 d, 639 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.715 +0.200 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.02413 +0.00094 −0.00084, i 89.82 +0.13 −0.17°, b 0.143 +0.132 −0.100, a/R★ 45.17 +1.69 −1.51.

**Velocities:** no velocities.

![Kepler-276 c folded, Kepler](figures/Kepler-276_c_kepler_fold.svg)

## Kepler-276 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.76) | — | — | — | — | — | — | — | not run |
| Kepler | 21 | folded (SNR 9.97) | — | 0.02277 +0.00146 −0.00144 | 89.34 +0.09 −0.08 | 0.724 +0.057 −0.084 | 62.48 +3.15 −2.85 | 4.303 +0.378 −0.323 | 518 +68 −64 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455686.19150 ± 0.00381, P 48.6487732 ± 0.00044 d, 469 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 1.715 +0.200 −0.166 g/cm³, every a/R★ from it): Rp/R★ 0.02311 +0.00142 −0.00145, i 89.28 +0.08 −0.06°, b 0.751 +0.049 −0.070, a/R★ 59.87 +2.24 −2.00.

**Velocities:** no velocities.

![Kepler-276 d folded, Kepler](figures/Kepler-276_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-276 b, Kepler-276 c, Kepler-276 d subtracted; 55,099 points over 246.345 d, white noise 51450 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.097503 d | 12330 | 0.398 | 6.224 | 69 | candidate |
| 1.68291 d | 12110 | 0.517 | 5.66 | 46 | candidate |
| 0.6414514 d | 8217 | 0.431 | 5.646 | 119 | candidate |
| 3.116173 d | 14080 | 0.632 | 5.255 | 24 | candidate |
| 1.24462 d | 8536 | 0.643 | 5.238 | 64 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-276 b, Kepler-276 c, Kepler-276 d subtracted; 675,948 points over 1459.46 d, white noise 605.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.44451 d | 513.5 | 2.1 | 6.005 | 11 | candidate |
| 9.89668 d | 173.6 | 1.56 | 5.491 | 107 | alias |
| 11.56768 d | 179.2 | 1.65 | 5.485 | 96 | unstable |
| 2.469669 d | 108.9 | 0.988 | 5.469 | 184 | candidate |
| 1.862851 d | 109.2 | 0.733 | 5.445 | 240 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-276 b, Kepler-276 c, Kepler-276 d subtracted; 731,354 points over 5594.69 d, white noise 1543 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.04359 d | 250.3 | 4.53 | 5.317 | 19 | alias |
| 13.46656 d | 205.7 | 1.3 | 4.857 | 52 | residue |
| 23.88884 d | 179.6 | 2.67 | 4.804 | 48 | alias |
| 27.77065 d | 276.7 | 1.16 | 4.701 | 31 | alias |
| 10.20759 d | 198.1 | 0.855 | 4.577 | 51 | alias (one transit deviates (epoch 94, 6.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

