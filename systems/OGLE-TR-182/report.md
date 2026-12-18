# OGLE-TR-182

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 466884459 | 5 | 2 min | 88,798 | 2458570 to 2460775 |

## OGLE-TR-182 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** OGLE-TR-182 b subtracted; 86,742 points over 2204.7 d, white noise 311800 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 5.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8066172 d | 71490 | 2.21 | 6.005 | 153 | candidate |
| 0.5722094 d | 47600 | 4.68 | 5.61 | 221 | candidate |
| 69.69084 d | 469900 | 3.43 | 5.225 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 0.537748 d | 52590 | 2.34 | 5.144 | 230 | alias |
| 1.575887 d | 79890 | 3.76 | 5.058 | 81 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

