# HATS-49

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281541545 | 8 | 2 min | 119,550 | 2460155 to 2461233 |

## HATS-49 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 38 | 4.31 | 0.11097 +0.00164 −0.00198 | 88.16 +0.16 −0.14 | 0.448 +0.031 −0.037 | 13.93 +0.12 −0.12 | 2.317 +0.028 −0.026 | 12314 +366 −435 | ok, 38 windows |

**All missions on one line:** 38 times over 2.9 yr; T0 2460954.539866 ± 0.000596, P 4.14802799 ± 6.6e-6 d; χ²ᵣ 1.744, scatter 6.092 min (median error 4.31 min). No flag.

No period stands out in the O − C.

Period change (not significant): -2514 ± 2020 ms/yr (ΔBIC 0.9434).

![O − C of HATS-49 b](figures/HATS-49_b_oc.svg)

![HATS-49 b folded, TESS](figures/HATS-49_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-49 b subtracted; 118,912 points over 1077.93 d, white noise 10800 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.79982 d | 8722 | 0.383 | 5.629 | 5 | candidate |
| 98.79195 d | 5114 | 1.86 | 5.435 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 2.027216 d | 1199 | 0.965 | 4.796 | 82 | candidate |
| 6.60157 d | 3260 | 0.565 | 4.729 | 20 | candidate |
| 4.731516 d | 1893 | 0.794 | 4.705 | 39 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

