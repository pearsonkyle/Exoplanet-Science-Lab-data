# Kepler-184

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63119782 | 4 | 2 min | 72,491 | 2460313 to 2460559 |
| Kepler | kplr007445445 | 34 | 29 min, 59 s | 1,154,790 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 4 sectors; 5-95 % range 13.14 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 18 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-184 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.39) | — | — | — | — | — | — | — | not run |
| Kepler | 112 | 100 | 7.63 | 0.02604 +0.00046 −0.00047 | 89.02 +0.31 −0.24 | 0.406 +0.078 −0.119 | 23.80 +1.06 −0.92 | 3.234 +0.032 −0.034 | 678 +24 −24 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.39; 7.1 and above the same search at other phases are needed).

Kepler fit: 50 of 100 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 100 times over 4.0 yr; T0 2455740.374057 ± 0.000551, P 10.68757300 ± 1.5e-5 d; χ²ᵣ 1.3, scatter 9.596 min (median error 7.63 min). No flag.

No period stands out in the O − C.

Period change (not significant): -666.9 ± 2370 ms/yr (ΔBIC 4.502).

![O − C of Kepler-184 b](figures/Kepler-184_b_oc.svg)

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.190 +0.141 −0.153 g/cm³, every a/R★ from it): Rp/R★ 0.02573 +0.00070 −0.00073, i 89.17 +0.27 −0.21°, b 0.340 +0.080 −0.109, a/R★ 23.65 +0.50 −0.56.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 38170 m/s, mass < 501.2 M Jup (95%), e held.

![Kepler-184 b folded, Kepler](figures/Kepler-184_b_kepler_fold.svg)

## Kepler-184 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.2) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 33.7) | — | 0.02021 +0.00036 −0.00037 | 89.66 +0.23 −0.21 | 0.220 +0.124 −0.143 | 36.57 +0.88 −1.24 | 4.213 +0.043 −0.042 | 409 +15 −15 | ok, 55 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455700.10648 ± 0.00368, P 20.3029939 ± 0.000177 d, 395 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 36 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.190 +0.141 −0.153 g/cm³, every a/R★ from it): Rp/R★ 0.02050 +0.00056 −0.00054, i 89.76 +0.16 −0.20°, b 0.150 +0.124 −0.099, a/R★ 36.27 +0.77 −0.86.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 25900 m/s, mass < 404.3 M Jup (95%), e held.

![Kepler-184 c folded, Kepler](figures/Kepler-184_c_kepler_fold.svg)

## Kepler-184 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 32.2) | — | 0.02320 +0.00044 −0.00049 | 89.17 +0.08 −0.07 | 0.668 +0.033 −0.042 | 46.04 +1.78 −1.72 | 3.733 +0.076 −0.072 | 538 +21 −23 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 46 transits folded at one period: T0 2455698.88382 ± 0.00317, P 29.0223194 ± 0.000218 d, 485 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 26 windows (the model integrates over the longer exposure).

**Timing:** no transit could be timed one by one.

**All 3 planets of the star in one fit** (Kepler; one stellar density, 2.190 +0.141 −0.153 g/cm³, every a/R★ from it): Rp/R★ 0.02335 +0.00054 −0.00052, i 89.13 +0.04 −0.05°, b 0.699 +0.022 −0.023, a/R★ 46.02 +0.97 −1.09.

**Transits and velocities in one fit** (4 velocities: Gaia RVS, 4): the sets are too coarse for this planet: K < 56820 m/s, mass < 1497 M Jup (95%); the velocities vary far beyond what the planet can cause (another star, or the sets' own noise), e held.

![Kepler-184 d folded, Kepler](figures/Kepler-184_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-184 b, Kepler-184 c, Kepler-184 d subtracted; 72,135 points over 246.344 d, white noise 13790 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.256884 d | 6977 | 0.294 | 5.418 | 16 | alias |
| 9.542482 d | 3075 | 2.35 | 5.41 | 11 | candidate |
| 5.262848 d | 3283 | 1.05 | 5.23 | 19 | candidate |
| 0.7823921 d | 1345 | 0.879 | 5.141 | 132 | candidate |
| 2.143905 d | 4236 | 0.25 | 5.079 | 45 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-184 b, Kepler-184 c, Kepler-184 d subtracted; 1,151,449 points over 1459.46 d, white noise 1130 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.238269 d | 110.9 | 0.721 | 6.157 | 95 | candidate |
| 22.993 d | 138.3 | 1.28 | 6.077 | 41 | candidate |
| 0.6889935 d | 44 | 0.342 | 5.827 | 1128 | alias |
| 5.014759 d | 57.45 | 1.42 | 5.758 | 218 | alias |
| 7.237735 d | 87.68 | 0.874 | 5.738 | 109 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-184 b, Kepler-184 c, Kepler-184 d subtracted; 1,224,189 points over 5594.69 d, white noise 1153 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.99294 d | 142.1 | 1.28 | 6.283 | 46 | candidate |
| 8.23821 d | 100.5 | 0.849 | 6.07 | 108 | candidate |
| 8.659046 d | 108.1 | 0.704 | 5.766 | 101 | alias |
| 7.369026 d | 69.86 | 1.39 | 5.743 | 161 | alias |
| 10.01161 d | 69.91 | 1.79 | 5.671 | 127 | alias |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

