# EPIC 206317286

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 250956593 | 2 | 2 min | 25,355 | 2459448 to 2460829 |
| K2 | ktwo206317286 | 1 | 29 min | 3,094 | 2456978 to 2457046 |

## EPIC 206317286 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| K2 | 43 | not recovered (fold SNR 5.9) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.9; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## EPIC 206317286 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| K2 | 4 | folded (SNR 9.3) | — | 0.45516 +0.23687 −0.23374 | 87.51 +0.42 −0.44 | 1.423 +0.236 −0.246 | 32.72 +1.40 −1.33 | 1.344 +0.136 −0.123 | 207173 +271743 −158145 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 4 transits folded at one period: T0 2457012.84732 ± 0.00619, P 17.4866879 ± 0.00547 d, 574 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 9326 m/s, mass < 104.1 M Jup (95%), e held.

![EPIC 206317286 c folded, K2](figures/EPIC_206317286_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 206317286 b, EPIC 206317286 c subtracted; 25,239 points over 1380.79 d, white noise 6986 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.114528 d | 1832 | 0.66 | 5.709 | 32 | candidate |
| 1.100828 d | 1382 | 1.02 | 5.398 | 33 | candidate |
| 7.04349 d | 2774 | 1.32 | 5.382 | 6 | alias |
| 1.475932 d | 2622 | 0.358 | 5.346 | 25 | candidate |
| 1.459705 d | 1746 | 0.938 | 5.26 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 206317286 b, EPIC 206317286 c subtracted; 3,044 points over 68.6098 d, white noise 216.8 ppm; periods 0.5 to 34.305 d; the periodogram's noise floor is SNR 4.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.885961 d | 13260 | 0.614 | 16.02 | 0 | alias (0 transits with data) |
| 21.33906 d | 5958 | 0.662 | 16.02 | 0 |  (0 transits with data) |
| 8.33999 d | 6454 | 0.338 | 16 | 0 |  (0 transits with data) |
| 18.39293 d | 5229 | 0.406 | 15.98 | 0 |  (0 transits with data) |
| 17.5645 d | 5268 | 0.619 | 15.98 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

