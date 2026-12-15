# Kepler-1867

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271348323 | 10 | 30 min, 10 min, 2 min | 91,970 | 2458683 to 2460559 |
| Kepler | kplr007762723 | 18 | 29 min | 65,263 | 2454954 to 2456424 |

## Kepler-1867 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 4.12) | — | — | — | — | — | — | — | not run |
| Kepler | 137 | folded (SNR 10.8) | — | 0.00735 +0.00037 −0.00035 | 87.53 +0.43 −0.34 | 0.620 +0.060 −0.082 | 14.43 +0.75 −0.68 | 4.149 +0.165 −0.165 | 54 +6 −5 | ok, 134 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 148 transits folded at one period: T0 2455684.41819 ± 0.0041, P 9.8873849 ± 0.0000955 d, 48.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1867 b folded, Kepler](figures/Kepler-1867_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1867 b subtracted; 91,550 points over 1875.84 d, white noise 4361 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.29991 d | 4175 | 2.47 | 6.954 | 4 | candidate |
| 63.38525 d | 3511 | 2.48 | 6.835 | 4 | candidate |
| 93.35149 d | 3608 | 2.27 | 6.762 | 4 | alias |
| 88.90686 d | 10030 | 1.62 | 6.478 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 74.17322 d | 3424 | 3.46 | 6.435 | 3 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1867 b subtracted; 65,026 points over 1470.42 d, white noise 134.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.99332 d | 49.5 | 0.694 | 5.807 | 0 |  (0 transits with data) |
| 49.98359 d | 78.91 | 2.21 | 5.699 | 27 | candidate |
| 7.748675 d | 46.46 | 0.976 | 5.691 | 0 |  (0 transits with data) |
| 6.201876 d | 39.99 | 1 | 5.503 | 11 | candidate |
| 7.515418 d | 50.56 | 0.748 | 5.485 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

