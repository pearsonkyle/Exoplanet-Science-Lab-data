# Kepler-1863

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123416041 | 7 | 30 min, 10 min, 2 min | 59,192 | 2458683 to 2460533 |
| Kepler | kplr007584650 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1863 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 10.2) | — | 0.00914 +0.00046 −0.00051 | 89.16 +0.22 −0.18 | 0.524 +0.089 −0.123 | 35.84 +1.71 −1.61 | 8.290 +0.404 −0.452 | 84 +9 −9 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 32 transits folded at one period: T0 2455668.20869 ± 0.00854, P 44.9970778 ± 0.000906 d, 78.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1863 b folded, Kepler](figures/Kepler-1863_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1863 b subtracted; 58,831 points over 1849.77 d, white noise 4710 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.02264 d | 322300 | 0.315 | 80.15 | 0 | residue (0 transits with data) |
| 75.45437 d | 326900 | 0.264 | 80.15 | 0 | residue (0 transits with data) |
| 97.1634 d | 322200 | 0.315 | 80.15 | 0 | residue (0 transits with data) |
| 76.3187 d | 322200 | 0.315 | 80.15 | 0 | residue (0 transits with data) |
| 89.29729 d | 169900 | 0.264 | 58.93 | 0 | residue (0 transits with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1863 b subtracted; 65,068 points over 1470.42 d, white noise 153.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.14732 d | 68.05 | 1.26 | 5.953 | 56 | alias |
| 1.376993 d | 46.78 | 0.241 | 5.77 | 0 |  (0 transits with data) |
| 17.44027 d | 70.1 | 1.38 | 5.637 | 52 | candidate |
| 0.6884946 d | 26.12 | 0.348 | 5.462 | 0 |  (0 transits with data) |
| 4.886574 d | 43.55 | 0.867 | 5.394 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

