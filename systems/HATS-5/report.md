# HATS-5

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139733308 | 7 | 2 min | 115,953 | 2458438 to 2461345 |

## HATS-5 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | 40 | 1.37 | 0.10695 +0.00090 −0.00112 | 88.62 +0.44 −0.29 | 0.315 +0.058 −0.093 | 12.99 +0.32 −0.28 | 3.001 +0.017 −0.017 | 11439 +194 −239 | ok, 40 windows |

**All missions on one line:** 40 times over 7.9 yr; T0 2460541.788391 ± 0.000151, P 4.76338876 ± 6.6e-7 d; χ²ᵣ 0.967, scatter 1.372 min (median error 1.37 min). No flag.

No period stands out in the O − C.

Period change (not significant): -24.35 ± 87.2 ms/yr (ΔBIC 3.611).

![O − C of HATS-5 b](figures/HATS-5_b_oc.svg)

![HATS-5 b folded, TESS](figures/HATS-5_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-5 b subtracted; 114,773 points over 2907.1 d, white noise 2898 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.93142 d | 1202 | 6.96 | 7.309 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 92.06044 d | 1787 | 3.01 | 7.26 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 60.26428 d | 1087 | 8.98 | 7.039 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 96.80002 d | 957.6 | 8.98 | 6.733 | 2 | alias (single event: one transit carries 86% of the SNR²) |
| 68.51533 d | 1467 | 3.01 | 5.963 | 2 | candidate (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

