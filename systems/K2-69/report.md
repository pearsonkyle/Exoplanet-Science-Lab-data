# K2-69

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 39928614 | 2 | 2 min | 26,084 | 2459448 to 2460829 |
| K2 | ktwo206162305 | 1 | 29 min | 3,159 | 2456977 to 2457046 |

## K2-69 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.31) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 7 | 5.56 | 0.04690 +0.00264 −0.00265 | 88.63 +0.63 −0.48 | 0.647 +0.115 −0.244 | 26.92 +4.76 −3.63 | 1.647 +0.101 −0.090 | 2200 +255 −241 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.31; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2457011.045566 ± 0.001500, P 7.06538789 ± 5.2e-4 d; χ²ᵣ 0.8378, scatter 4.498 min (median error 5.56 min). No flag.

![O − C of K2-69 b](figures/K2-69_b_oc.svg)

![K2-69 b folded, K2](figures/K2-69_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-69 b subtracted; 25,966 points over 1380.82 d, white noise 15510 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.677166 d | 9022 | 1.27 | 6.355 | 4 | candidate |
| 0.9261652 d | 3598 | 0.708 | 5.656 | 39 | candidate |
| 1.027809 d | 3328 | 0.868 | 5.645 | 36 | candidate |
| 2.142056 d | 4527 | 0.935 | 5.637 | 18 | candidate |
| 6.173763 d | 5408 | 2.17 | 5.457 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-69 b subtracted; 3,137 points over 69.0797 d, white noise 413.7 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 5.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7969567 d | 274.8 | 0.49 | 4.696 | 0 |  (0 transits with data) |
| 0.510886 d | 125.9 | 0.88 | 3.886 | 0 |  (0 transits with data) |
| 0.9397166 d | 189.4 | 0.746 | 3.737 | 0 |  (0 transits with data) |
| 0.6130745 d | 191.6 | 0.49 | 3.714 | 0 |  (0 transits with data) |
| 0.5926306 d | 143.3 | 0.687 | 3.71 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
