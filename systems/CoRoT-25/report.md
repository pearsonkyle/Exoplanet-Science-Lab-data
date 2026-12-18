# CoRoT-25

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 130038122 | 1 | 2 min | 11,989 | 2460480 to 2460506 |

## CoRoT-25 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.49) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.49; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-25 b subtracted; 11,899 points over 26.4056 d, white noise 42190 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.48351 d | 22760 | 0.42 | 5.165 | 10 | candidate |
| 2.896583 d | 13940 | 1.63 | 4.922 | 6 | candidate |
| 3.179375 d | 21850 | 0.756 | 4.69 | 5 | candidate |
| 3.822184 d | 15710 | 1.66 | 4.583 | 4 | unstable |
| 1.618303 d | 14960 | 0.674 | 4.522 | 11 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

