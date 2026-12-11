# HD 715

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272125414 | 3 | 2 min | 39,543 | 2459448 to 2460233 |

## HD 715 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 2.46 | 0.04174 +0.00057 −0.00060 | 89.06 +0.28 −0.22 | 0.377 +0.074 −0.103 | 27.02 +1.00 −0.91 | 13.337 +0.124 −0.116 | 1742 +48 −50 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![HD 715 b folded, TESS](figures/HD_715_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 715 b subtracted; 39,355 points over 785.293 d, white noise 419.5 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 5.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.12769 d | 534.5 | 8.33 | 11.37 | 3 | alias (single event: one transit carries 78% of the SNR²) |
| 23.0484 d | 574.2 | 13 | 11.2 | 2 | alias (single event: one transit carries 81% of the SNR²) |
| 23.7689 d | 575.7 | 15.6 | 11.14 | 2 | alias (single event: one transit carries 81% of the SNR²) |
| 14.70919 d | 636.2 | 21.5 | 10.14 | 1 |  (1 transit with data) |
| 15.63556 d | 584.6 | 14.5 | 10.11 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

