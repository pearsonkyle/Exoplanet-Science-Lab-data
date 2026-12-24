# K2-325

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 8918021 | 3 | 2 min | 40,685 | 2459448 to 2460828 |
| K2 | ktwo246074965 | 2 | 29 min, 59 s | 18,250 | 2457738 to 2458384 |

## K2-325 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.3) | — | — | — | — | — | — | — | not run |
| K2 | 11 | folded (SNR 28.8) | — | 0.52870 +0.20335 −0.24818 | 87.57 +0.47 −0.37 | 1.391 +0.214 −0.262 | 32.86 +0.97 −0.93 | 1.023 +0.060 −0.057 | 279526 +256368 −200835 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.3; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 15 transits folded at one period: T0 2458062.52249 ± 0.00115, P 6.9280688 ± 0.0000428 d, 6700 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-325 b folded, K2](figures/K2-325_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-325 b subtracted; 40,480 points over 1380.25 d, white noise 30810 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.27852 d | 32100 | 0.473 | 6.054 | 3 | untested |
| 1.428202 d | 13670 | 0.165 | 5.593 | 40 | candidate |
| 0.9516126 d | 5746 | 0.646 | 5.582 | 59 | candidate |
| 1.69677 d | 8097 | 0.54 | 5.401 | 32 | candidate |
| 4.27849 d | 13340 | 0.49 | 5.373 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-325 b subtracted; 17,985 points over 645.876 d, white noise 7430 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 7.83. Listed: 42.88554 d (4180 ppm, SNR 15.58, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.851661 d | 23790 | 0.172 | 24.07 | 1 | unstable (1 transit with data) |
| 11.77763 d | 21350 | 0.0952 | 23.55 | 1 | alias (1 transit with data) |
| 19.38204 d | 22010 | 0.66 | 23.5 | 0 | alias (0 transits with data) |
| 15.70913 d | 21970 | 0.31 | 23.4 | 0 | alias (0 transits with data) |
| 13.25387 d | 22880 | 0.345 | 23.39 | 0 | threshold (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
