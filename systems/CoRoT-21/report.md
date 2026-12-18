# CoRoT-21

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 280420719 | 3 | 2 min | 46,260 | 2458468 to 2460689 |

## CoRoT-21 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.46) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.46; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-21 b subtracted; 46,082 points over 2220.61 d, white noise 64240 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.36701 d | 17480 | 12.2 | 7.002 | 3 | alias (single event: one transit carries 90% of the SNR²) |
| 38.80207 d | 17480 | 12.2 | 7.002 | 3 | alias (single event: one transit carries 90% of the SNR²) |
| 35.10663 d | 17480 | 12.2 | 7.001 | 3 | alias (single event: one transit carries 90% of the SNR²) |
| 40.9607 d | 18050 | 10.3 | 6.992 | 2 | alias (single event: one transit carries 91% of the SNR²) |
| 36.86463 d | 18050 | 10.3 | 6.992 | 2 | alias (single event: one transit carries 91% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

