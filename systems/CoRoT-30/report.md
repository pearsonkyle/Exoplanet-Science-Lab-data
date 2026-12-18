# CoRoT-30

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 320636129 | 1 | 2 min | 11,776 | 2460480 to 2460506 |

## CoRoT-30 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.53) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.53; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-30 b subtracted; 11,686 points over 26.4055 d, white noise 65440 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9736946 d | 39030 | 0.241 | 5.293 | 16 | candidate |
| 7.078313 d | 51540 | 0.942 | 4.904 | 2 | unstable (single event: one transit carries 60% of the SNR²) |
| 0.5773196 d | 9194 | 2.03 | 4.886 | 29 | candidate |
| 1.94194 d | 37610 | 0.441 | 4.82 | 8 | candidate |
| 0.6153606 d | 19450 | 0.518 | 4.783 | 25 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

