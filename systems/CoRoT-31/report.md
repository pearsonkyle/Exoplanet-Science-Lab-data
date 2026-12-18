# CoRoT-31

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 250595183 | 1 | 2 min | 13,456 | 2460666 to 2460689 |

## CoRoT-31 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.23) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.23; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-31 b subtracted; 13,381 points over 22.6859 d, white noise 37020 ppm; periods 0.5 to 11.343 d; the periodogram's noise floor is SNR 2.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.853824 d | 9033 | 3.61 | 4.875 | 7 | alias (single event: one transit carries 52% of the SNR²) |
| 2.391819 d | 13290 | 1.22 | 4.734 | 8 | candidate (single event: one transit carries 51% of the SNR²) |
| 2.040389 d | 14710 | 0.754 | 4.459 | 9 | candidate |
| 1.976921 d | 15850 | 0.684 | 4.422 | 9 | candidate |
| 1.735471 d | 9784 | 1.48 | 4.28 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

