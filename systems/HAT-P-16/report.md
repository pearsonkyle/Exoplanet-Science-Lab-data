# HAT-P-16

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 191284318 | 3 | 2 min | 47,636 | 2458765 to 2460610 |

## HAT-P-16 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | 25 | 0.568 | 0.10551 +0.00047 −0.00054 | 88.05 +0.53 −0.39 | 0.270 +0.048 −0.070 | 7.74 +0.12 −0.11 | 3.021 +0.010 −0.009 | 11132 +100 −115 | ok, 25 windows |

**All missions on one line:** 25 times over 5.0 yr; T0 2459849.449032 ± 0.000081, P 2.77596732 ± 3.1e-7 d; χ²ᵣ 0.7177, scatter 0.5373 min (median error 0.568 min). No flag.

No period stands out in the O − C.

Period change (not significant): -29.02 ± 37.5 ms/yr (ΔBIC 2.619).

![O − C of HAT-P-16 b](figures/HAT-P-16_b_oc.svg)

![HAT-P-16 b folded, TESS](figures/HAT-P-16_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-16 b subtracted; 47,429 points over 1845.61 d, white noise 1367 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.24737 d | 1114 | 1.68 | 6.684 | 2 | alias (single event: one transit carries 51% of the SNR²) |
| 35.47335 d | 1071 | 1.82 | 6.608 | 2 | alias (single event: one transit carries 50% of the SNR²) |
| 39.20739 d | 1069 | 1.82 | 6.597 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 29.79804 d | 835.5 | 1.98 | 6.387 | 3 | alias |
| 1.611781 d | 317.6 | 0.685 | 5.884 | 42 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

