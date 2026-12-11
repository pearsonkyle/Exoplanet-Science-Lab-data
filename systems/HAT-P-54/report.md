# HAT-P-54

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 284326455 | 5 | 2 min | 77,310 | 2459474 to 2460286 |
| K2 | ktwo202126849 | 1 | 29 min | 1,529 | 2456769 to 2456805 |

## HAT-P-54 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 30 | 30 | 1.03 | 0.15925 +0.00135 −0.00175 | 87.06 +0.13 −0.11 | 0.740 +0.017 −0.022 | 14.40 +0.24 −0.23 | 1.802 +0.019 −0.016 | 25360 +433 −555 | ok, 30 windows |
| K2 | 9 | 9 | 1.62 | 0.16023 +0.00280 −0.00276 | 86.97 +0.16 −0.14 | 0.757 +0.022 −0.025 | 14.30 +0.34 −0.30 | 1.792 +0.029 −0.032 | 25675 +906 −877 | ok, 9 windows |

**All missions on one line:** 39 times over 9.6 yr; T0 2459316.387957 ± 0.000120, P 3.79985226 ± 3.9e-7 d; χ²ᵣ 0.97, scatter 1.577 min (median error 1.04 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1.491 ± 28.7 ms/yr (ΔBIC 3.661).

![O − C of HAT-P-54 b](figures/HAT-P-54_b_oc.svg)

![HAT-P-54 b folded, TESS](figures/HAT-P-54_b_tess_fold.svg)

![HAT-P-54 b folded, K2](figures/HAT-P-54_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-54 b subtracted; 77,039 points over 811.377 d, white noise 4056 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.96845 d | 4034 | 1.15 | 6.862 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 13.4937 d | 3926 | 0.316 | 6.859 | 7 | candidate |
| 28.77154 d | 2525 | 0.891 | 6.379 | 5 | candidate |
| 14.23956 d | 1713 | 1.24 | 5.932 | 7 | candidate |
| 6.749898 d | 1003 | 1.33 | 5.275 | 15 | alias (one transit deviates (epoch 115, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HAT-P-54 b subtracted; 1,485 points over 36.2049 d, white noise 734.9 ppm; periods 0.5 to 18.102 d; the periodogram's noise floor is SNR 6.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.96894 d | 12750 | 0.898 | 18.82 | 0 |  (0 transits with data) |
| 14.67655 d | 8317 | 1.75 | 15.8 | 1 |  (1 transit with data) |
| 8.639308 d | 7061 | 0.724 | 15.28 | 0 |  (0 transits with data) |
| 0.9807815 d | 41080 | 0.208 | 14.74 | 0 | residue (0 transits with data) |
| 1.491879 d | 11430 | 0.117 | 13.72 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

