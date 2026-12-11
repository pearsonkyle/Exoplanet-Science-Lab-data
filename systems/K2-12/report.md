# K2-12

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 396972464 | 2 | 2 min | 33,152 | 2459527 to 2459579 |
| K2 | ktwo201613023 | 1 | 29 min | 3,513 | 2456810 to 2456890 |

## K2-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.87) | — | — | — | — | — | — | — | not run |
| K2 | 9 | 8 | 7.98 | 0.01956 +0.00046 −0.00046 | 89.22 +0.49 −0.47 | 0.208 +0.121 −0.129 | 15.28 +0.28 −0.32 | 4.119 +0.086 −0.092 | 382 +18 −18 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.87; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 0.2 yr; T0 2456848.501250 ± 0.001750, P 8.28233601 ± 5.6e-4 d; χ²ᵣ 0.4314, scatter 4.62 min (median error 7.98 min). No flag.

![O − C of K2-12 b](figures/K2-12_b_oc.svg)

![K2-12 b folded, K2](figures/K2-12_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-12 b subtracted; 33,065 points over 52.1425 d, white noise 2859 ppm; periods 0.5 to 26.071 d; the periodogram's noise floor is SNR 2.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.374562 d | 674.8 | 0.58 | 5.047 | 34 | candidate |
| 1.771213 d | 477.5 | 1.25 | 4.673 | 27 | candidate |
| 7.464128 d | 1448 | 0.763 | 4.655 | 5 | candidate |
| 3.915892 d | 629.6 | 1.58 | 4.636 | 12 | candidate |
| 4.741379 d | 789.9 | 1.15 | 4.635 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-12 b subtracted; 3,475 points over 79.9292 d, white noise 90.21 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.93181 d | 633.2 | 1.2 | 7.611 | 0 |  (0 transits with data) |
| 8.603904 d | 169.5 | 1.47 | 6.269 | 4 | unstable |
| 1.962999 d | 102.7 | 0.674 | 6.017 | 0 |  (0 transits with data) |
| 4.301605 d | 139 | 0.835 | 5.88 | 0 |  (0 transits with data) |
| 3.770583 d | 118.2 | 0.783 | 5.745 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

