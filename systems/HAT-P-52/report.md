# HAT-P-52

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 436875934 | 6 | 30 min, 2 min | 77,255 | 2458791 to 2460636 |

## HAT-P-52 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 49 | 46 | 2.93 | 0.11262 +0.00155 −0.00175 | 87.41 +0.85 −0.60 | 0.417 +0.076 −0.123 | 9.23 +0.42 −0.38 | 2.360 +0.032 −0.029 | 12683 +352 −391 | ok, 46 windows |

**All missions on one line:** 46 times over 5.0 yr; T0 2459720.908322 ± 0.000298, P 2.75359627 ± 1.8e-6 d; χ²ᵣ 0.514, scatter 2.373 min (median error 2.93 min). No flag.

No period stands out in the O − C.

Period change (not significant): -4.203 ± 185 ms/yr (ΔBIC 3.828).

![O − C of HAT-P-52 b](figures/HAT-P-52_b_oc.svg)

![HAT-P-52 b folded, TESS](figures/HAT-P-52_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-52 b subtracted; 76,918 points over 1845.32 d, white noise 6806 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 60.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 32.85721 d | 83120 | 0.719 | 72.06 | 2 | alias |
| 35.35566 d | 70970 | 0.679 | 65.93 | 2 | alias (odd/even depths differ by 47.4σ (3407 and 109331 ppm): an eclipsing binary at 70.7113 d?) |
| 63.37147 d | 160800 | 0.415 | 60.63 | 0 |  (0 transits with data) |
| 35.93473 d | 60050 | 0.629 | 59.08 | 3 | alias (odd/even depths differ by 40.8σ (1515 and 89712 ppm): an eclipsing binary at 71.8695 d?) |
| 33.65757 d | 54100 | 0.667 | 57.49 | 3 | alias (odd/even depths differ by 36.5σ (2997 and 77582 ppm): an eclipsing binary at 67.3151 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

