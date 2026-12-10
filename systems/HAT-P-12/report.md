# HAT-P-12

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198108326 | 6 | 30 min, 2 min | 51,937 | 2458739 to 2460424 |

## HAT-P-12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | 28 | 0.73 | 0.13804 +0.00101 −0.00103 | 88.63 +0.31 −0.25 | 0.277 +0.047 −0.059 | 11.58 +0.15 −0.17 | 2.346 +0.012 −0.012 | 19054 +279 −284 | ok, 28 windows |

**All missions on one line:** 28 times over 4.6 yr; T0 2459579.367230 ± 0.000099, P 3.21305759 ± 5.4e-7 d; χ²ᵣ 0.4862, scatter 0.5399 min (median error 0.73 min). No flag.

No period stands out in the O − C.

Period change (not significant): -40.68 ± 68.2 ms/yr (ΔBIC 2.977).

![O − C of HAT-P-12 b](figures/HAT-P-12_b_oc.svg)

![HAT-P-12 b folded, TESS](figures/HAT-P-12_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-12 b subtracted; 51,650 points over 1684.84 d, white noise 2650 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 6.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.19463 d | 3687 | 1.49 | 9.693 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 44.75241 d | 3691 | 1.49 | 9.693 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 53.41416 d | 3691 | 1.49 | 9.692 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 48.60678 d | 3642 | 1.26 | 9.3 | 1 |  (1 transit with data) |
| 42.37515 d | 3640 | 1.26 | 9.292 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

