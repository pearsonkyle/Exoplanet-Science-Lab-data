# HATS-10

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 126325985 | 1 | 2 min | 15,538 | 2460803 to 2460828 |

## HATS-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | 7 | 2.81 | 0.09186 +0.00198 −0.00199 | 87.75 +1.19 −0.86 | 0.341 +0.111 −0.174 | 8.69 +0.35 −0.38 | 3.030 +0.051 −0.049 | 8439 +368 −361 | ok, 7 windows |

**All missions on one line:** 7 times over 0.1 yr; T0 2460814.252200 ± 0.000741, P 3.31287140 ± 3.0e-4 d; χ²ᵣ 0.6214, scatter 2.003 min (median error 2.81 min). No flag.

![O − C of HATS-10 b](figures/HATS-10_b_oc.svg)

![HATS-10 b folded, TESS](figures/HATS-10_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-10 b subtracted; 15,467 points over 25.0339 d, white noise 4465 ppm; periods 0.5 to 12.517 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.47338 d | 2960 | 1.08 | 5.577 | 3 | candidate |
| 6.907553 d | 2879 | 0.774 | 5.331 | 4 | candidate |
| 7.200603 d | 2341 | 1.06 | 4.919 | 4 | candidate |
| 2.959701 d | 1800 | 0.792 | 4.76 | 8 | unstable |
| 2.278387 d | 1914 | 0.546 | 4.703 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

