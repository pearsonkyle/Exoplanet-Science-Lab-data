# HAT-P-41

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 398895470 | 2 | 2 min | 23,292 | 2459770 to 2460533 |

## HAT-P-41 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 14 | 0.746 | 0.10240 +0.00049 −0.00040 | 88.77 +0.82 −0.88 | 0.120 +0.082 −0.079 | 5.54 +0.04 −0.07 | 4.099 +0.015 −0.014 | 10486 +101 −83 | ok, 14 windows |

**All missions on one line:** 14 times over 2.1 yr; T0 2460196.848993 ± 0.000199, P 2.69404981 ± 1.5e-6 d; χ²ᵣ 1.835, scatter 1.052 min (median error 0.746 min). No flag.

No period stands out in the O − C.

Period change (not significant): 7979 ± 5570 ms/yr (ΔBIC -1.13).

![O − C of HAT-P-41 b](figures/HAT-P-41_b_oc.svg)

![HAT-P-41 b folded, TESS](figures/HAT-P-41_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-41 b subtracted; 23,140 points over 763.235 d, white noise 1442 ppm; periods 0.5 to 23.862 d; the periodogram's noise floor is SNR 5.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.57571 d | 2361 | 4.81 | 12.17 | 2 | untested (single event: one transit carries 63% of the SNR²) |
| 21.55494 d | 2361 | 4.81 | 12.17 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 20.95619 d | 2361 | 4.81 | 12.17 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 12.4379 d | 2881 | 4.12 | 9.785 | 1 |  (1 transit with data) |
| 4.168176 d | 1121 | 3.07 | 8.65 | 7 | alias (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 15.4) |

![Periodogram, TESS](figures/residual_tess.svg)

