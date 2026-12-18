# Kepler-1346

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63066410 | 4 | 2 min | 71,043 | 2460313 to 2460559 |
| Kepler | kplr008885643 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1346 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 2.75) | — | — | — | — | — | — | — | not run |
| Kepler | 397 | folded (SNR 18.7) | — | 0.01197 +0.00045 −0.00049 | 86.75 +0.58 −0.51 | 0.619 +0.068 −0.089 | 10.94 +0.59 −0.56 | 1.903 +0.102 −0.086 | 143 +11 −11 | ok, 394 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 425 transits folded at one period: T0 2455693.01754 ± 0.00177, P 3.4016698 ± 0.0000143 d, 131 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1346 b folded, Kepler](figures/Kepler-1346_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1346 b subtracted; 70,660 points over 246.344 d, white noise 16190 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.33563 d | 9965 | 2.19 | 6.18 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 1.056708 d | 1017 | 3.14 | 5.153 | 94 | candidate |
| 0.8277051 d | 1393 | 1.4 | 5.046 | 115 | candidate |
| 0.528256 d | 625.3 | 3.76 | 4.906 | 189 | alias |
| 0.6474726 d | 1311 | 1.09 | 4.774 | 152 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1346 b subtracted; 64,579 points over 1459.45 d, white noise 248.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.426651 d | 56.98 | 0.77 | 5.924 | 0 |  (0 transits with data) |
| 3.17087 d | 83.47 | 0.46 | 5.839 | 0 |  (0 transits with data) |
| 8.309328 d | 85.44 | 1.01 | 5.531 | 11 | candidate |
| 0.5663504 d | 36.46 | 0.338 | 5.177 | 0 |  (0 transits with data) |
| 2.337253 d | 50.42 | 0.698 | 5.083 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

