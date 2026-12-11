# HATS-67

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272212970 | 7 | 30 min, 2 min | 99,286 | 2458569 to 2461125 |

## HATS-67 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 103 | 96 | 3.79 | 0.12640 +0.00173 −0.00200 | 79.09 +0.26 −0.28 | 0.853 +0.009 −0.010 | 4.51 +0.06 −0.07 | 2.056 +0.032 −0.031 | 15978 +439 −501 | ok, 96 windows |

**All missions on one line:** 96 times over 7.0 yr; T0 2460421.460323 ± 0.000283, P 1.60918418 ± 5.7e-7 d; χ²ᵣ 1.064, scatter 4.605 min (median error 3.79 min). No flag.

No period stands out in the O − C.

Period change (not significant): 39.64 ± 52.7 ms/yr (ΔBIC 3.962).

![O − C of HATS-67 b](figures/HATS-67_b_oc.svg)

![HATS-67 b folded, TESS](figures/HATS-67_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-67 b subtracted; 98,837 points over 2555.86 d, white noise 7240 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 30.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.34322 d | 48750 | 0.351 | 31.05 | 2 | alias |
| 27.06092 d | 34350 | 0.35 | 26.53 | 3 | alias (odd/even depths differ by 19.8σ (5962 and 57652 ppm): an eclipsing binary at 54.1218 d?) |
| 13.9071 d | 30350 | 0.28 | 25.25 | 5 | alias (odd/even depths differ by 21.0σ (5487 and 53782 ppm): an eclipsing binary at 27.8142 d?) |
| 25.6944 d | 29250 | 0.344 | 24.31 | 4 | alias (odd/even depths differ by 19.8σ (1093 and 49762 ppm): an eclipsing binary at 51.3888 d?) |
| 13.16036 d | 19930 | 0.275 | 20.75 | 9 | threshold (odd/even depths differ by 14.5σ (2484 and 30891 ppm): an eclipsing binary at 26.3207 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

