# HAT-P-13

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 20096620 | 1 | 2 min | 16,611 | 2459580 to 2459607 |

## HAT-P-13 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 0.886 | 0.08486 +0.00050 −0.00054 | 82.26 +0.30 −0.29 | 0.740 +0.013 −0.014 | 5.45 +0.10 −0.10 | 3.306 +0.023 −0.023 | 7201 +85 −92 | ok, 8 windows |

**All missions on one line:** 8 times over 0.1 yr; T0 2459594.644938 ± 0.000212, P 2.91640717 ± 7.7e-5 d; χ²ᵣ 0.2428, scatter 0.3714 min (median error 0.886 min). No flag.

![O − C of HAT-P-13 b](figures/HAT-P-13_b_oc.svg)

![HAT-P-13 b folded, TESS](figures/HAT-P-13_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-13 b subtracted; 16,566 points over 26.5891 d, white noise 939.3 ppm; periods 0.5 to 13.295 d; the periodogram's noise floor is SNR 2.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.695062 d | 484.4 | 0.394 | 5.666 | 13 | candidate |
| 2.490057 d | 453.8 | 0.485 | 4.894 | 9 | unstable |
| 1.541998 d | 234.1 | 1.03 | 4.759 | 16 | candidate |
| 1.244963 d | 449.1 | 0.213 | 4.543 | 18 | candidate |
| 0.8475997 d | 229.1 | 0.504 | 4.37 | 27 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

