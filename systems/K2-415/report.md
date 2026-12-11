# K2-415

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 323687123 | 5 | 2 min, 3 min | 62,412 | 2459500 to 2461063 |

## K2-415 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | folded (SNR 12.1) | — | 0.05017 +0.00240 −0.00256 | 89.45 +0.33 −0.28 | 0.286 +0.140 −0.174 | 29.67 +0.93 −0.83 | 1.039 +0.034 −0.038 | 2517 +246 −250 | ok, 22 windows |

TESS: too shallow to time transit by transit; all 29 transits folded at one period: T0 2460281.83146 ± 0.000895, P 4.0179806 ± 0.00000798 d, 2790 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-415 b folded, TESS](figures/K2-415_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-415 b subtracted; 62,138 points over 1562.58 d, white noise 4520 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 5.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.37552 d | 6046 | 1.17 | 6.648 | 2 | untested (single event: one transit carries 51% of the SNR²) |
| 28.85773 d | 4514 | 1.09 | 6.001 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 10.61015 d | 3163 | 0.463 | 5.697 | 8 | candidate (single event: one transit carries 53% of the SNR²) |
| 38.93771 d | 5238 | 1.2 | 5.536 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 12.44598 d | 1389 | 3.53 | 5.497 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

