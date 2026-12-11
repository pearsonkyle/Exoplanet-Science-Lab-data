# HATS-71

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 234523599 | 10 | 2 min | 158,803 | 2458325 to 2461205 |

## HATS-71 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | 59 | 1.63 | 0.21448 +0.00232 −0.00264 | 88.92 +0.18 −0.16 | 0.318 +0.042 −0.053 | 16.86 +0.18 −0.18 | 2.019 +0.014 −0.013 | 46003 +1003 −1124 | ok, 59 windows |

**All missions on one line:** 59 times over 7.9 yr; T0 2459878.017572 ± 0.000147, P 3.79551896 ± 5.2e-7 d; χ²ᵣ 0.9974, scatter 1.626 min (median error 1.63 min). No flag.

No period stands out in the O − C.

Period change (not significant): 73.67 ± 46.4 ms/yr (ΔBIC 1.557).

![O − C of HATS-71 b](figures/HATS-71_b_oc.svg)

![HATS-71 b folded, TESS](figures/HATS-71_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-71 b subtracted; 158,012 points over 2879.19 d, white noise 14270 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.74064 d | 10350 | 1.52 | 7.054 | 3 | candidate (single event: one transit carries 50% of the SNR²) |
| 95.11123 d | 14200 | 1.08 | 6.965 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 10.13062 d | 5339 | 0.65 | 6.868 | 22 | candidate |
| 71.26032 d | 21220 | 0.425 | 6.71 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 98.40728 d | 19460 | 0.5 | 6.682 | 2 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

