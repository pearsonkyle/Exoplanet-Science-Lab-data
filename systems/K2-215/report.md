# K2-215

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376905329 | 3 | 2 min | 41,834 | 2459448 to 2460233 |
| K2 | ktwo220471666 | 1 | 29 min | 3,388 | 2457392 to 2457471 |

## K2-215 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |
| K2 | 10 | 10 | 5.6 | 0.02427 +0.00085 −0.00081 | 87.30 +0.27 −0.30 | 0.839 +0.028 −0.033 | 17.78 +1.35 −1.26 | 2.088 +0.080 −0.071 | 589 +42 −39 | ok, 10 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 10 times over 0.2 yr; T0 2457427.408323 ± 0.001120, P 8.26912254 ± 3.8e-4 d; χ²ᵣ 0.5155, scatter 5.232 min (median error 5.6 min). No flag.

No period stands out in the O − C.

![O − C of K2-215 b](figures/K2-215_b_oc.svg)

![K2-215 b folded, K2](figures/K2-215_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-215 b subtracted; 41,664 points over 785.07 d, white noise 4081 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.85972 d | 2205 | 1.51 | 6.337 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 12.54763 d | 1802 | 2.23 | 6.294 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 12.10422 d | 2540 | 1.47 | 6.274 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 4.072126 d | 1816 | 0.554 | 6.048 | 15 | candidate |
| 7.754335 d | 2257 | 0.667 | 5.713 | 7 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-215 b subtracted; 3,317 points over 78.4783 d, white noise 100 ppm; periods 0.5 to 39.239 d; the periodogram's noise floor is SNR 3.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.330097 d | 925.2 | 0.307 | 12.87 | 0 | residue (0 transits with data) |
| 27.18073 d | 1322 | 0.937 | 11.87 | 0 |  (0 transits with data) |
| 38.1555 d | 1322 | 1.04 | 11.8 | 0 |  (0 transits with data) |
| 28.41479 d | 1408 | 1.23 | 11.6 | 0 |  (0 transits with data) |
| 22.56422 d | 1417 | 0.52 | 11.58 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

