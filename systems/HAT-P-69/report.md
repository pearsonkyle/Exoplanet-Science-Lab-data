# HAT-P-69

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 379929661 | 4 | 30 min, 2 min | 50,194 | 2458492 to 2460717 |

## HAT-P-69 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | 20 | 0.655 | 0.08519 +0.00025 −0.00027 | 87.82 +0.47 −0.33 | 0.290 +0.039 −0.058 | 7.61 +0.12 −0.10 | 5.046 +0.013 −0.015 | 7258 +43 −46 | ok, 20 windows |

**All missions on one line:** 20 times over 6.1 yr; T0 2459840.928197 ± 0.000115, P 4.78695374 ± 7.1e-7 d; χ²ᵣ 1.061, scatter 0.9095 min (median error 0.655 min). No flag.

No period stands out in the O − C.

Period change (not significant): -31.69 ± 67.9 ms/yr (ΔBIC 2.765).

![O − C of HAT-P-69 b](figures/HAT-P-69_b_oc.svg)

![HAT-P-69 b folded, TESS](figures/HAT-P-69_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-69 b subtracted; 49,936 points over 2225.28 d, white noise 817.3 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.87154 d | 978.1 | 1.42 | 8.475 | 3 | candidate (single event: one transit carries 67% of the SNR²; odd/even depths differ by 3.0σ) |
| 47.0208 d | 522.2 | 4.35 | 7.66 | 3 | candidate |
| 23.51007 d | 471.2 | 3.97 | 7.629 | 4 | alias |
| 41.52706 d | 850.6 | 3.97 | 7.565 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 58.63582 d | 779 | 3.99 | 7.507 | 2 | candidate (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

