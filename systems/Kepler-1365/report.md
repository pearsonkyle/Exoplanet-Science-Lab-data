# Kepler-1365

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63122176 | 8 | 10 min, 2 min | 88,089 | 2459391 to 2460559 |
| Kepler | kplr006607357 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1365 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |
| Kepler | 177 | folded (SNR 13.4) | — | 0.00796 +0.00030 −0.00031 | 86.08 +0.47 −0.38 | 0.678 +0.043 −0.056 | 9.94 +0.44 −0.39 | 4.435 +0.192 −0.183 | 63 +5 −5 | ok, 176 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455691.18716 ± 0.00381, P 7.6999199 ± 0.0000691 d, 52 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1365 b folded, Kepler](figures/Kepler-1365_b_kepler_fold.svg)

## Kepler-1365 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.61) | — | — | — | — | — | — | — | not run |
| Kepler | 280 | folded (SNR 12.2) | — | 0.00690 +0.00030 −0.00029 | 84.77 +0.68 −0.59 | 0.659 +0.050 −0.062 | 7.22 +0.35 −0.30 | 3.871 +0.161 −0.182 | 48 +4 −4 | ok, 277 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.61; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 305 transits folded at one period: T0 2455689.13448 ± 0.00331, P 4.7746602 ± 0.0000372 d, 40.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1365 c folded, Kepler](figures/Kepler-1365_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1365 b, Kepler-1365 c subtracted; 87,655 points over 1168.56 d, white noise 4777 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5850024 d | 335.1 | 4.68 | 7.269 | 361 | threshold |
| 0.5006925 d | 321.1 | 3.93 | 6.822 | 416 | alias (inconsistent depths: χ²/dof 1.3) |
| 95.20812 d | 9319 | 1.23 | 6.646 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 1.001398 d | 520.4 | 2.37 | 6.251 | 208 | candidate |
| 1.17001 d | 370.6 | 5.57 | 6.222 | 180 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1365 b, Kepler-1365 c subtracted; 65,040 points over 1470.42 d, white noise 136.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.873156 d | 37.79 | 0.419 | 6.031 | 0 |  (0 transits with data) |
| 1.331941 d | 32.65 | 0.385 | 5.859 | 0 |  (0 transits with data) |
| 31.25206 d | 59.12 | 2.57 | 5.664 | 44 | candidate |
| 2.148412 d | 31.4 | 0.616 | 5.603 | 0 |  (0 transits with data) |
| 2.946493 d | 29.76 | 0.912 | 5.491 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

