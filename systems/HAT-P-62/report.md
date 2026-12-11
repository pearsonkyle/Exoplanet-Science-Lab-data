# HAT-P-62

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 453064665 | 3 | 2 min | 40,033 | 2459911 to 2460663 |

## HAT-P-62 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | 22 | 1.93 | 0.09710 +0.00089 −0.00097 | 87.80 +0.72 −0.48 | 0.266 +0.054 −0.084 | 6.94 +0.11 −0.10 | 3.115 +0.020 −0.020 | 9429 +173 −188 | ok, 22 windows |

**All missions on one line:** 22 times over 2.0 yr; T0 2460234.580504 ± 0.000275, P 2.64532381 ± 2.4e-6 d; χ²ᵣ 0.7256, scatter 1.628 min (median error 1.93 min). No flag.

No period stands out in the O − C.

Period change (not significant): -558 ± 765 ms/yr (ΔBIC 2.56).

![O − C of HAT-P-62 b](figures/HAT-P-62_b_oc.svg)

![HAT-P-62 b folded, TESS](figures/HAT-P-62_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-62 b subtracted; 39,750 points over 751.345 d, white noise 3229 ppm; periods 0.5 to 38.047 d; the periodogram's noise floor is SNR 4.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6551439 d | 365.6 | 1.2 | 5.374 | 89 | alias |
| 1.115128 d | 687.6 | 0.513 | 5.306 | 54 | candidate |
| 1.24919 d | 555 | 0.959 | 5.237 | 44 | candidate |
| 4.323459 d | 1045 | 1.11 | 4.836 | 10 | candidate |
| 1.681719 d | 591.3 | 0.913 | 4.791 | 34 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

