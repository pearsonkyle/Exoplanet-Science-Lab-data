# K2-46

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 49430892 | 3 | 2 min | 47,142 | 2459527 to 2460285 |
| K2 | ktwo201403446 | 1 | 29 min | 3,453 | 2456810 to 2456890 |

## K2-46 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 11.1 | 0.01671 +0.00044 −0.00048 | 89.50 +0.34 −0.47 | 0.184 +0.164 −0.126 | 21.25 +0.73 −0.93 | 6.824 +0.199 −0.166 | 279 +15 −16 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.2 yr; T0 2456834.487788 ± 0.003300, P 19.15410553 ± 3.9e-3 d; χ²ᵣ 0.1122, scatter 2.075 min (median error 11.1 min). No flag.

![O − C of K2-46 b](figures/K2-46_b_oc.svg)

![K2-46 b folded, K2](figures/K2-46_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-46 b subtracted; 46,983 points over 758.936 d, white noise 2675 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.32027 d | 1106 | 4.82 | 6.204 | 2 | untested (single event: one transit carries 56% of the SNR²) |
| 23.1151 d | 1163 | 3.38 | 5.835 | 3 | candidate |
| 3.224482 d | 464.4 | 2.31 | 5.757 | 22 | candidate |
| 4.472357 d | 724.2 | 1.53 | 5.695 | 13 | candidate |
| 8.737018 d | 579.4 | 4.16 | 5.608 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-46 b subtracted; 3,392 points over 79.9293 d, white noise 92.94 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.3361 d | 421.4 | 1.03 | 8.77 | 0 |  (0 transits with data) |
| 38.33963 d | 734 | 2.57 | 8.762 | 1 |  (1 transit with data) |
| 32.95538 d | 550.6 | 0.963 | 8.572 | 0 |  (0 transits with data) |
| 19.60529 d | 595.5 | 0.958 | 8.42 | 0 |  (0 transits with data) |
| 16.23741 d | 421.3 | 0.825 | 7.49 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

