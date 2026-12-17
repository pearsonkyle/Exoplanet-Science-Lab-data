# Kepler-800

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158275161 | 2 | 2 min | 34,732 | 2460507 to 2460559 |
| Kepler | kplr008612847 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-800 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | folded (SNR 32.9) | — | 0.02727 +0.00053 −0.00057 | 89.65 +0.24 −0.29 | 0.175 +0.136 −0.119 | 28.58 +0.68 −0.92 | 3.803 +0.073 −0.051 | 744 +29 −31 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455695.97901 ± 0.00316, P 14.1317818 ± 0.000106 d, 790 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-800 b folded, Kepler](figures/Kepler-800_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-800 b subtracted; 34,565 points over 52.6507 d, white noise 35120 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.941971 d | 12110 | 0.409 | 5.174 | 24 | candidate |
| 2.349992 d | 14510 | 0.337 | 5.155 | 20 | candidate |
| 6.615857 d | 13500 | 0.945 | 5.079 | 8 | alias |
| 3.307883 d | 12730 | 0.637 | 5.056 | 14 | candidate |
| 16.45659 d | 18600 | 1.71 | 4.979 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-800 b subtracted; 64,584 points over 1459.45 d, white noise 554.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8346698 d | 109.5 | 0.345 | 5.787 | 0 |  (0 transits with data) |
| 1.889933 d | 103.8 | 0.831 | 5.652 | 0 |  (0 transits with data) |
| 1.978948 d | 105.2 | 0.846 | 5.615 | 0 |  (0 transits with data) |
| 1.212413 d | 99.19 | 0.56 | 5.559 | 0 |  (0 transits with data) |
| 0.9066803 d | 77.24 | 0.652 | 5.381 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

