# OGLE-TR-132

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 465144510 | 6 | 2 min | 107,064 | 2458570 to 2460775 |

## OGLE-TR-132 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 88 | not recovered (fold SNR 3.78) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.78; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** OGLE-TR-132 b subtracted; 106,632 points over 2204.63 d, white noise 291600 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9002842 d | 13540 | 7 | 6.697 | 171 | alias (one transit deviates (epoch 30, -6.9σ; another planet's transit or a gap's edge?)) |
| 0.8920492 d | 19140 | 3.88 | 6.593 | 170 | candidate |
| 1.782634 d | 29520 | 2.46 | 6.044 | 84 | residue |
| 27.22199 d | 166500 | 2.5 | 5.919 | 3 | candidate |
| 50.66577 d | 85700 | 8.08 | 5.837 | 3 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

