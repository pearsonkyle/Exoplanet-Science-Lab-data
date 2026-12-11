# HATS-74 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219189765 | 5 | 2 min | 79,521 | 2458544 to 2461099 |

## HATS-74 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 68 | 63 | 3.14 | 0.17367 +0.00341 −0.00354 | 88.27 +0.63 −0.45 | 0.270 +0.068 −0.098 | 8.92 +0.10 −0.10 | 1.698 +0.017 −0.017 | 30160 +1197 −1218 | ok, 63 windows |

**All missions on one line:** 63 times over 7.0 yr; T0 2459907.399656 ± 0.000278, P 1.73185429 ± 5.6e-7 d; χ²ᵣ 0.8506, scatter 3.008 min (median error 3.14 min). No flag.

No period stands out in the O − C.

Period change (not significant): 18 ± 46.9 ms/yr (ΔBIC 3.996).

![O − C of HATS-74 A b](figures/HATS-74_A_b_oc.svg)

![HATS-74 A b folded, TESS](figures/HATS-74_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-74 A b subtracted; 79,206 points over 2554.59 d, white noise 21650 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 6.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.54597 d | 17030 | 1.19 | 8.217 | 4 | candidate (single event: one transit carries 58% of the SNR²) |
| 71.31941 d | 20420 | 1.54 | 7.875 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 44.57435 d | 20800 | 1.54 | 7.873 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 59.26736 d | 22030 | 1.19 | 7.778 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 23.77311 d | 11720 | 1.54 | 7.72 | 6 | alias (single event: one transit carries 54% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (6033 and 15853 ppm): an eclipsing binary at 47.5462 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

