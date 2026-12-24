# Kepler-1588

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 298965827 | 12 | 30 min, 10 min, 2 min | 100,659 | 2458683 to 2460559 |
| Kepler | kplr010722485 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1588 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 2.97) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | folded (SNR 10.2) | — | 0.00783 +0.00048 −0.00041 | 86.79 +0.44 −0.46 | 0.661 +0.088 −0.066 | 11.88 +0.55 −0.50 | 3.898 +0.125 −0.481 | 61 +8 −6 | ok, 174 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 184 transits folded at one period: T0 2455697.86149 ± 0.00263, P 7.8492732 ± 0.000049 d, 64.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1588 b folded, Kepler](figures/Kepler-1588_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1588 b subtracted; 100,083 points over 1875.84 d, white noise 7200 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.82524 d | 229600 | 0.313 | 38.26 | 0 | threshold (0 transits with data) |
| 87.68923 d | 142900 | 0.313 | 31.02 | 0 | alias (0 transits with data) |
| 73.73612 d | 142500 | 0.313 | 30.41 | 0 | alias (0 transits with data) |
| 72.84186 d | 136000 | 0.313 | 29.97 | 0 | alias (0 transits with data) |
| 68.23599 d | 48000 | 0.313 | 18.94 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1588 b subtracted; 64,573 points over 1459.45 d, white noise 169 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.673106 d | 41.38 | 0.454 | 5.942 | 0 |  (0 transits with data) |
| 11.78361 d | 62.22 | 1.38 | 5.928 | 82 | residue |
| 0.5124337 d | 24.32 | 0.373 | 5.71 | 0 |  (0 transits with data) |
| 2.945908 d | 24.07 | 1.9 | 5.314 | 451 | alias |
| 4.457419 d | 38.38 | 1.09 | 5.179 | 56 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
