# CoRoT-17

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 218299312 | 1 | 2 min | 12,320 | 2460480 to 2460506 |

## CoRoT-17 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.11) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.11; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-17 b subtracted; 12,230 points over 26.4055 d, white noise 50930 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.896696 d | 37960 | 0.696 | 5.268 | 3 | candidate |
| 0.5057801 d | 12420 | 0.508 | 4.997 | 35 | candidate |
| 4.027802 d | 26430 | 1.29 | 4.977 | 3 | residue (single event: one transit carries 58% of the SNR²) |
| 7.770941 d | 30520 | 1.41 | 4.915 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 1.628564 d | 17690 | 0.651 | 4.72 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

