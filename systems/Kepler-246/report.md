# Kepler-246

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272484980 | 2 | 2 min | 36,546 | 2460507 to 2460559 |
| Kepler | kplr007134976 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-246 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.87) | — | — | — | — | — | — | — | not run |
| Kepler | 296 | folded (SNR 61.3) | — | 0.02403 +0.00057 −0.00056 | 88.64 +0.54 −0.40 | 0.348 +0.091 −0.131 | 14.71 +0.53 −0.52 | 2.301 +0.035 −0.035 | 578 +28 −27 | ok, 149 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 313 transits folded at one period: T0 2455693.25337 ± 0.00193, P 4.6018173 ± 0.0000211 d, 628 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-246 b folded, Kepler](figures/Kepler-246_b_kepler_fold.svg)

## Kepler-246 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 120 | folded (SNR 18.6) | — | 0.01608 +0.00053 −0.00056 | 89.23 +0.38 −0.25 | 0.356 +0.105 −0.167 | 26.61 +1.03 −0.99 | 3.041 +0.095 −0.073 | 259 +17 −18 | ok, 117 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 130 transits folded at one period: T0 2455697.34706 ± 0.00266, P 11.1872231 ± 0.0000705 d, 254 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-246 c folded, Kepler](figures/Kepler-246_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-246 b, Kepler-246 c subtracted; 36,398 points over 52.654 d, white noise 39130 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.792097 d | 15710 | 1.33 | 5.486 | 6 | candidate |
| 3.480015 d | 17400 | 0.389 | 5.397 | 16 | alias |
| 1.319645 d | 9557 | 0.509 | 5.351 | 40 | candidate |
| 2.767982 d | 12980 | 0.633 | 5.289 | 17 | candidate |
| 0.8089199 d | 6008 | 0.688 | 4.873 | 62 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-246 b, Kepler-246 c subtracted; 64,572 points over 1459.45 d, white noise 326.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.74911 d | 285.2 | 2.58 | 6.583 | 15 | candidate (one transit deviates (epoch 1, -3.1σ; another planet's transit or a gap's edge?)) |
| 22.99658 d | 91.27 | 4.92 | 5.944 | 58 | candidate |
| 1.785494 d | 87.12 | 0.373 | 5.564 | 0 |  (0 transits with data) |
| 2.736088 d | 78.27 | 0.684 | 5.503 | 0 |  (0 transits with data) |
| 0.6905575 d | 65.77 | 0.233 | 5.371 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

