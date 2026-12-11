# HATS-63

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 178879588 | 8 | 30 min, 2 min | 114,952 | 2458438 to 2461345 |

## HATS-63 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | 61 | 3.72 | 0.11477 +0.00092 −0.00094 | 84.82 +0.14 −0.14 | 0.732 +0.012 −0.013 | 8.11 +0.10 −0.10 | 2.436 +0.024 −0.025 | 13173 +211 −216 | ok, 61 windows |

**All missions on one line:** 61 times over 8.0 yr; T0 2460524.017868 ± 0.000330, P 3.05665001 ± 9.7e-7 d; χ²ᵣ 1.019, scatter 4.341 min (median error 3.72 min). No flag.

No period stands out in the O − C.

Period change (not significant): 360.5 ± 132 ms/yr (ΔBIC -3.516).

![O − C of HATS-63 b](figures/HATS-63_b_oc.svg)

![HATS-63 b folded, TESS](figures/HATS-63_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-63 b subtracted; 113,776 points over 2907.25 d, white noise 7470 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.56632 d | 5239 | 3.41 | 8.169 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 66.42346 d | 3081 | 4.03 | 6.718 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 14.28089 d | 1895 | 4.1 | 6.608 | 8 | candidate (inconsistent depths: χ²/dof 6.1) |
| 3.579628 d | 975.4 | 2 | 6.295 | 52 | unstable |
| 25.09987 d | 1837 | 2.72 | 5.678 | 9 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

