# HD 110113

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 73228647 | 5 | 2 min | 82,330 | 2458571 to 2461125 |

## HD 110113 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | folded (SNR 23) | — | 0.01991 +0.00049 −0.00048 | 88.17 +0.93 −0.78 | 0.261 +0.102 −0.132 | 8.14 +0.18 −0.23 | 2.353 +0.040 −0.035 | 396 +20 −19 | ok, 46 windows |

TESS: too shallow to time transit by transit; all 53 transits folded at one period: T0 2459847.95410 ± 0.00206, P 2.5404562 ± 0.00000711 d, 399 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 110113 b folded, TESS](figures/HD_110113_b_tess_fold.svg)

## HD 110113 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 13) | — | 0.02331 +0.00126 −0.00116 | 86.67 +0.12 −0.12 | 0.900 +0.012 −0.013 | 15.51 +0.42 −0.41 | 1.620 +0.072 −0.069 | 544 +61 −53 | ok, 18 windows |

TESS: too shallow to time transit by transit; all 22 transits folded at one period: T0 2459850.37449 ± 0.00135, P 6.7418489 ± 0.0000123 d, 429 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HD 110113 c folded, TESS](figures/HD_110113_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 110113 b, HD 110113 c subtracted; 82,017 points over 2554.25 d, white noise 803.6 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 6.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.11774 d | 776.6 | 3 | 10.34 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 84.66398 d | 776.5 | 3 | 10.34 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 63.49799 d | 776.5 | 3 | 10.34 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 88.89718 d | 776.3 | 3 | 10.33 | 2 | alias (single event: one transit carries 70% of the SNR²) |
| 59.26479 d | 776.3 | 3 | 10.33 | 2 | alias (single event: one transit carries 70% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)
