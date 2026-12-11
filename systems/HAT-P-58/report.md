# HAT-P-58

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 9443323 | 4 | 30 min, 2 min | 38,806 | 2458816 to 2460663 |

## HAT-P-58 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | 20 | 3.21 | 0.08849 +0.00090 −0.00092 | 85.68 +0.39 −0.36 | 0.535 +0.033 −0.036 | 7.11 +0.17 −0.15 | 4.109 +0.036 −0.033 | 7830 +161 −163 | ok, 20 windows |

**All missions on one line:** 20 times over 5.0 yr; T0 2460046.257994 ± 0.000500, P 4.01383451 ± 3.5e-6 d; χ²ᵣ 0.585, scatter 2.521 min (median error 3.21 min). No flag.

No period stands out in the O − C.

Period change (not significant): 406.4 ± 364 ms/yr (ΔBIC 1.749).

![O − C of HAT-P-58 b](figures/HAT-P-58_b_oc.svg)

![HAT-P-58 b folded, TESS](figures/HAT-P-58_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-58 b subtracted; 38,525 points over 1846.67 d, white noise 3822 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 5.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.500032 d | 1135 | 0.331 | 6.331 | 36 | candidate |
| 0.6187832 d | 286.4 | 2.22 | 5.743 | 124 | alias |
| 5.084412 d | 774.3 | 2.37 | 5.7 | 17 | candidate |
| 1.301081 d | 482.8 | 1.52 | 5.498 | 60 | alias |
| 4.519326 d | 564.6 | 3.3 | 5.452 | 19 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

