# Kepler-316

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159522175 | 2 | 2 min | 35,397 | 2460507 to 2460559 |
| Kepler | kplr008230616 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-316 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 1.66) | — | — | — | — | — | — | — | not run |
| Kepler | 599 | folded (SNR 30.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 642 transits folded at one period: T0 2455694.50197 ± 0.00109, P 2.2404853 ± 0.00000577 d, 381 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-316 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.46) | — | — | — | — | — | — | — | not run |
| Kepler | 198 | folded (SNR 28.2) | — | 0.02225 +0.00048 −0.00046 | 88.21 +0.20 −0.18 | 0.593 +0.038 −0.048 | 18.94 +0.69 −0.68 | 2.293 +0.032 −0.033 | 495 +21 −20 | ok, 165 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 213 transits folded at one period: T0 2455695.36175 ± 0.00197, P 6.8277541 ± 0.000032 d, 452 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-316 c folded, Kepler](figures/Kepler-316_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-316 b, Kepler-316 c subtracted; 35,217 points over 52.6509 d, white noise 20980 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.311603 d | 7923 | 0.306 | 5.843 | 37 | candidate |
| 1.02846 d | 5496 | 0.38 | 5.108 | 48 | candidate |
| 3.322777 d | 8996 | 0.426 | 5.007 | 15 | candidate |
| 1.661303 d | 5919 | 0.445 | 4.735 | 30 | candidate |
| 1.878388 d | 4743 | 0.757 | 4.565 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-316 b, Kepler-316 c subtracted; 64,585 points over 1459.45 d, white noise 427.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.735564 d | 87.5 | 0.581 | 5.533 | 0 |  (0 transits with data) |
| 0.7334985 d | 70.29 | 0.37 | 5.445 | 0 |  (0 transits with data) |
| 2.067162 d | 73.98 | 0.928 | 5.406 | 0 |  (0 transits with data) |
| 0.6781028 d | 59.29 | 0.459 | 5.298 | 0 |  (0 transits with data) |
| 0.9368701 d | 82.27 | 0.308 | 5.155 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

