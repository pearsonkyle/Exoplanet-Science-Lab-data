# HAT-P-38

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 285272237 | 3 | 30 min, 2 min | 30,719 | 2458791 to 2460636 |

## HAT-P-38 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 1.58 | 0.09476 +0.00118 −0.00146 | 88.08 +0.68 −0.44 | 0.441 +0.078 −0.141 | 12.44 +0.71 −0.57 | 3.031 +0.037 −0.036 | 8980 +224 −275 | ok, 14 windows |

**All missions on one line:** 14 times over 5.0 yr; T0 2460039.415286 ± 0.000360, P 4.64033053 ± 3.1e-6 d; χ²ᵣ 1.336, scatter 2.124 min (median error 1.58 min). No flag.

No period stands out in the O − C.

Period change (not significant): -48.52 ± 278 ms/yr (ΔBIC 2.598).

![O − C of HAT-P-38 b](figures/HAT-P-38_b_oc.svg)

![HAT-P-38 b folded, TESS](figures/HAT-P-38_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-38 b subtracted; 30,511 points over 1845.3 d, white noise 2585 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.56847 d | 1452 | 5.54 | 8.005 | 2 | untested (single event: one transit carries 63% of the SNR²) |
| 36.99424 d | 1452 | 5.54 | 8.005 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 31.80207 d | 1452 | 5.54 | 8.005 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 34.85996 d | 1452 | 5.54 | 8.004 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 29.23739 d | 1452 | 5.54 | 8.004 | 2 | alias (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

