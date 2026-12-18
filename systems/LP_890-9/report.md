# LP 890-9

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 44898913 | 7 | 2 min | 104,055 | 2458411 to 2461318 |

## LP 890-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | folded (SNR 13.4) | — | 0.08228 +0.00435 −0.00433 | 88.73 +0.31 −0.26 | 0.525 +0.091 −0.124 | 23.61 +0.85 −0.83 | 0.836 +0.039 −0.039 | 6771 +735 −694 | ok, 58 windows |

TESS: too shallow to time transit by transit; all 69 transits folded at one period: T0 2459865.49980 ± 0.000646, P 2.7298989 ± 0.0000021 d, 7320 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![LP 890-9 b folded, TESS](figures/LP_890-9_b_tess_fold.svg)

## LP 890-9 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 6.75) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.75; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LP 890-9 b, LP 890-9 c subtracted; 103,090 points over 2907.33 d, white noise 17420 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.69. Listed: 95.70355 d (18290 ppm, SNR 8.561, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.15652 d | 18290 | 1.26 | 8.561 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 95.70355 d | 18290 | 1.26 | 8.561 | 2 | candidate (single event: one transit carries 58% of the SNR²) |
| 87.72826 d | 18290 | 1.26 | 8.561 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 77.98067 d | 18290 | 1.26 | 8.561 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 63.80237 d | 18290 | 1.26 | 8.561 | 2 | alias (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

