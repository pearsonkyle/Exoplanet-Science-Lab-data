# HATS-6

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 33521996 | 8 | 2 min | 135,267 | 2458468 to 2461345 |

## HATS-6 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | 59 | 1.47 | 0.17845 +0.00187 −0.00199 | 88.14 +0.20 −0.19 | 0.443 +0.037 −0.042 | 13.61 +0.22 −0.23 | 2.041 +0.014 −0.014 | 31843 +672 −706 | ok, 59 windows |

**All missions on one line:** 59 times over 7.9 yr; T0 2460205.100576 ± 0.000134, P 3.32526738 ± 4.0e-7 d; χ²ᵣ 1.022, scatter 1.62 min (median error 1.47 min). No flag.

No period stands out in the O − C.

Period change (not significant): 56.47 ± 43.8 ms/yr (ΔBIC 2.378).

![O − C of HATS-6 b](figures/HATS-6_b_oc.svg)

![HATS-6 b folded, TESS](figures/HATS-6_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-6 b subtracted; 134,175 points over 2876.96 d, white noise 9140 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.32264 d | 6606 | 3.41 | 8.411 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 68.80858 d | 6605 | 3.41 | 8.41 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 82.041 d | 6601 | 3.41 | 8.398 | 2 | alias (single event: one transit carries 52% of the SNR²) |
| 41.02053 d | 5981 | 3.45 | 8.259 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 27.34018 d | 3725 | 2.95 | 7.95 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

