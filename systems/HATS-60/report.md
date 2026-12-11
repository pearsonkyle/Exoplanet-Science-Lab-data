# HATS-60

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 145750719 | 4 | 30 min, 2 min | 41,671 | 2458354 to 2460829 |

## HATS-60 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 23 | 3.11 | 0.07559 +0.00077 −0.00074 | 86.12 +0.35 −0.30 | 0.473 +0.030 −0.037 | 6.98 +0.11 −0.12 | 3.788 +0.030 −0.029 | 5714 +116 −112 | ok, 23 windows |

**All missions on one line:** 23 times over 6.8 yr; T0 2459771.202768 ± 0.000484, P 3.56080825 ± 1.8e-6 d; χ²ᵣ 1.141, scatter 3.496 min (median error 3.11 min). No flag.

No period stands out in the O − C.

Period change (not significant): 168.4 ± 184 ms/yr (ΔBIC 2.18).

![O − C of HATS-60 b](figures/HATS-60_b_oc.svg)

![HATS-60 b folded, TESS](figures/HATS-60_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-60 b subtracted; 41,491 points over 2474.39 d, white noise 3312 ppm; periods 0.5 to 56.752 d; the periodogram's noise floor is SNR 9.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.7409 d | 2697 | 2.78 | 8.497 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 53.31738 d | 2697 | 2.78 | 8.497 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 3.467316 d | 375.2 | 5.66 | 6.364 | 27 | residue |
| 0.8099381 d | 227.3 | 3.77 | 5.981 | 101 | alias |
| 1.733658 d | 273.5 | 5.44 | 5.969 | 49 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

