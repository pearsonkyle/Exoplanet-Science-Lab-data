# K2-387

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376938120 | 3 | 2 min | 41,182 | 2459448 to 2460233 |
| K2 | ktwo220696233 | 1 | 29 min | 3,304 | 2457392 to 2457471 |

## K2-387 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 6.64) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 2.3 | 0.11470 +0.00241 −0.00235 | 89.26 +0.06 −0.06 | 0.720 +0.030 −0.039 | 55.47 +2.39 −2.10 | 3.369 +0.077 −0.070 | 13156 +559 −535 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.64; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.2 yr; T0 2457430.714176 ± 0.000861, P 28.73405079 ± 9.5e-4 d; χ²ᵣ 0.3677, scatter 0.9172 min (median error 2.3 min). No flag.

![O − C of K2-387 b](figures/K2-387_b_oc.svg)

![K2-387 b folded, K2](figures/K2-387_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-387 b subtracted; 41,024 points over 784.985 d, white noise 20630 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.090887 d | 9109 | 1.42 | 6.912 | 8 | candidate |
| 21.26538 d | 9453 | 2.1 | 6.309 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 1.226536 d | 5173 | 0.634 | 6.258 | 46 | candidate |
| 2.025231 d | 5844 | 0.81 | 6.097 | 27 | candidate |
| 14.7212 d | 13210 | 2.09 | 6.007 | 2 | alias (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-387 b subtracted; 3,207 points over 78.458 d, white noise 837.1 ppm; periods 0.5 to 39.229 d; the periodogram's noise floor is SNR 4.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.22031 d | 9646 | 0.9 | 18.81 | 0 | threshold (0 transits with data) |
| 29.45425 d | 8634 | 0.913 | 17.21 | 0 | residue (0 transits with data) |
| 26.07923 d | 11160 | 0.88 | 17.06 | 0 | unstable (0 transits with data) |
| 21.00826 d | 14110 | 0.619 | 16.72 | 0 |  (0 transits with data) |
| 21.72582 d | 13070 | 0.689 | 16.72 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

