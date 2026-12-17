# Kepler-642

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270705735 | 10 | 30 min, 10 min, 2 min | 90,710 | 2458683 to 2460559 |
| Kepler | kplr007124613 | 17 | 29 min, 59 s | 99,682 | 2454954 to 2456424 |

## Kepler-642 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 4.45) | — | — | — | — | — | — | — | not run |
| Kepler | 277 | folded (SNR 27.2) | — | 0.01534 +0.00056 −0.00050 | 87.51 +1.22 −0.83 | 0.441 +0.116 −0.204 | 10.11 +0.59 −0.59 | 3.058 +0.133 −0.118 | 235 +18 −15 | ok, 277 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 305 transits folded at one period: T0 2455688.49841 ± 0.00227, P 4.4174671 ± 0.0000237 d, 258 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-642 b folded, Kepler](figures/Kepler-642_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-642 b subtracted; 90,263 points over 1875.84 d, white noise 4369 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.06327 d | 48820 | 0.411 | 18.71 | 1 |  (1 transit with data) |
| 98.34693 d | 46310 | 0.411 | 17.08 | 0 |  (0 transits with data) |
| 99.43471 d | 32280 | 0.411 | 15.52 | 1 |  (1 transit with data) |
| 61.53076 d | 28110 | 0.411 | 14.26 | 1 |  (1 transit with data) |
| 85.17022 d | 24920 | 0.453 | 13.54 | 2 | candidate (odd/even depths differ by 9.8σ (44505 and 4306 ppm): an eclipsing binary at 170.3404 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-642 b subtracted; 99,352 points over 1470.42 d, white noise 126.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.609416 d | 20.55 | 16.6 | 6.289 | 804 | alias (inconsistent depths: χ²/dof 1.3) |
| 53.67445 d | 109 | 16 | 5.835 | 23 | alias |
| 4.827687 d | 29.9 | 18.1 | 5.552 | 270 | alias |
| 3.21995 d | 30.02 | 9.05 | 4.798 | 396 | alias |
| 33.41215 d | 71.63 | 13.7 | 4.376 | 39 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

