# Kepler-303

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164460208 | 7 | 2 min | 117,710 | 2459391 to 2460533 |
| Kepler | kplr007871954 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-303 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 86 | not recovered (fold SNR 3.67) | — | — | — | — | — | — | — | not run |
| Kepler | 692 | folded (SNR 40.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.67; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 742 transits folded at one period: T0 2455694.10774 ± 0.00127, P 1.9370263 ± 0.00000582 d, 268 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-303 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 1.6) | — | — | — | — | — | — | — | not run |
| Kepler | 184 | folded (SNR 27.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.6; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 206 transits folded at one period: T0 2455696.57508 ± 0.000915, P 7.0611774 ± 0.0000153 d, 403 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-303 b, Kepler-303 c subtracted; 117,167 points over 1142.48 d, white noise 10390 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.70452 d | 7771 | 1.44 | 6.413 | 3 | candidate |
| 20.49583 d | 5236 | 1.05 | 6.388 | 7 | candidate |
| 10.34841 d | 3595 | 0.654 | 5.424 | 16 | candidate |
| 1.174648 d | 1302 | 0.56 | 5.399 | 141 | candidate |
| 5.38264 d | 1865 | 1.1 | 5.072 | 31 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-303 b, Kepler-303 c subtracted; 64,599 points over 1459.45 d, white noise 247.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.79478 d | 399.1 | 1.03 | 7.203 | 2 | candidate |
| 34.05127 d | 116.8 | 3.16 | 6.493 | 39 | candidate |
| 35.84871 d | 192 | 1.26 | 6.485 | 23 | candidate |
| 1.577622 d | 56.81 | 0.486 | 5.676 | 0 |  (0 transits with data) |
| 0.657599 d | 51.99 | 0.213 | 5.287 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

