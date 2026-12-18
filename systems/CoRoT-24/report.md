# CoRoT-24

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 36105482 | 3 | 2 min | 45,290 | 2458468 to 2460689 |

## CoRoT-24 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## CoRoT-24 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-24 b, CoRoT-24 c subtracted; 45,133 points over 2220.6 d, white noise 24540 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.02071 d | 18650 | 1.32 | 6.928 | 3 | candidate (single event: one transit carries 58% of the SNR²) |
| 7.779612 d | 7800 | 1.73 | 5.883 | 9 | alias |
| 1.258029 d | 8737 | 0.242 | 5.845 | 52 | candidate |
| 4.888761 d | 7401 | 1.35 | 5.682 | 12 | unstable |
| 8.821289 d | 10830 | 0.832 | 5.619 | 9 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

