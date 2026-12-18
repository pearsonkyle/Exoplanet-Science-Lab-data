# CoRoT-16

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 218299481 | 1 | 2 min | 12,217 | 2460480 to 2460506 |

## CoRoT-16 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 5.61) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.61; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-16 b subtracted; 12,125 points over 26.4055 d, white noise 39550 ppm; periods 0.5 to 10.313 d; the periodogram's noise floor is SNR 2.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.359442 d | 26190 | 0.717 | 5.613 | 4 | residue (single event: one transit carries 53% of the SNR²) |
| 2.144653 d | 12680 | 1.47 | 5.588 | 9 | alias |
| 1.072152 d | 8572 | 1.56 | 5.356 | 17 | alias |
| 4.311225 d | 13430 | 1.68 | 4.88 | 6 | unstable |
| 0.5376317 d | 3661 | 3.31 | 4.644 | 34 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

