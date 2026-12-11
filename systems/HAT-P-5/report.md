# HAT-P-5

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 76419763 | 7 | 2 min | 118,607 | 2459010 to 2460506 |

## HAT-P-5 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 58 | 58 | 0.933 | 0.11307 +0.00068 −0.00079 | 87.32 +0.50 −0.36 | 0.359 +0.042 −0.062 | 7.69 +0.15 −0.12 | 2.932 +0.013 −0.011 | 12785 +154 −179 | ok, 58 windows |

**All missions on one line:** 58 times over 4.1 yr; T0 2459899.589150 ± 0.000089, P 2.78847335 ± 4.8e-7 d; χ²ᵣ 1.111, scatter 1.001 min (median error 0.933 min). No flag.

No period stands out in the O − C.

Period change (not significant): 38.67 ± 76.2 ms/yr (ΔBIC 3.774).

![O − C of HAT-P-5 b](figures/HAT-P-5_b_oc.svg)

![HAT-P-5 b folded, TESS](figures/HAT-P-5_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-5 b subtracted; 118,095 points over 1496.03 d, white noise 2300 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.501488 d | 513.4 | 0.564 | 5.729 | 63 | unstable |
| 12.92777 d | 506.3 | 3.04 | 5.329 | 12 | candidate |
| 1.002906 d | 144.7 | 2.7 | 5.247 | 165 | alias |
| 3.338676 d | 383.4 | 1 | 4.926 | 47 | unstable |
| 7.29734 d | 681.9 | 0.534 | 4.481 | 23 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

