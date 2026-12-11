# HATS-75

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 44737596 | 6 | 2 min | 85,878 | 2458411 to 2461318 |

## HATS-75 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | 46 | 2.31 | 0.15459 +0.00180 −0.00198 | 88.09 +0.16 −0.14 | 0.401 +0.028 −0.033 | 12.04 +0.06 −0.07 | 1.920 +0.015 −0.014 | 23898 +560 −608 | ok, 46 windows |

**All missions on one line:** 46 times over 7.9 yr; T0 2460066.732994 ± 0.000241, P 2.78865501 ± 5.2e-7 d; χ²ᵣ 0.5936, scatter 1.949 min (median error 2.31 min). No flag.

No period stands out in the O − C.

Period change (not significant): -61.33 ± 74.7 ms/yr (ΔBIC 3.154).

![O − C of HATS-75 b](figures/HATS-75_b_oc.svg)

![HATS-75 b folded, TESS](figures/HATS-75_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-75 b subtracted; 85,008 points over 2907.33 d, white noise 12250 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 5.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.148 d | 5791 | 1.24 | 6.666 | 6 | candidate |
| 10.77825 d | 3766 | 1.2 | 6.076 | 12 | alias |
| 5.390222 d | 2524 | 1.3 | 6.047 | 25 | candidate |
| 8.903589 d | 4898 | 0.602 | 5.955 | 14 | candidate |
| 21.38752 d | 5307 | 0.815 | 5.738 | 8 | candidate (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

