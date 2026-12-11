# HATS-39

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 112604564 | 6 | 30 min, 2 min | 82,115 | 2458492 to 2461345 |

## HATS-39 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | 30 | 4.05 | 0.10343 +0.00113 −0.00125 | 85.10 +0.42 −0.45 | 0.688 +0.034 −0.037 | 8.06 +0.31 −0.32 | 3.767 +0.046 −0.047 | 10698 +235 −258 | ok, 30 windows |

**All missions on one line:** 30 times over 7.8 yr; T0 2460400.610132 ± 0.000512, P 4.57763414 ± 2.6e-6 d; χ²ᵣ 0.5755, scatter 3.503 min (median error 4.05 min). No flag.

No period stands out in the O − C.

Period change (not significant): -66.5 ± 195 ms/yr (ΔBIC 3.285).

![O − C of HATS-39 b](figures/HATS-39_b_oc.svg)

![HATS-39 b folded, TESS](figures/HATS-39_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-39 b subtracted; 81,514 points over 2853.58 d, white noise 5438 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5177301 d | 448.3 | 5.45 | 11.39 | 275 | threshold |
| 2.060763 d | 654.7 | 5.65 | 8.458 | 70 | threshold |
| 1.554393 d | 521.4 | 5.15 | 7.469 | 91 | alias |
| 1.026061 d | 458.7 | 4.18 | 7.063 | 137 | candidate |
| 46.91781 d | 2279 | 4.24 | 6.278 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

