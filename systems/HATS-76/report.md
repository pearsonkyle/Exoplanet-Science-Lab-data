# HATS-76

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170849515 | 7 | 2 min | 118,884 | 2458438 to 2461318 |

## HATS-76 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 89 | 76 | 4.61 | 0.17437 +0.00263 −0.00264 | 89.12 +0.60 −0.61 | 0.140 +0.098 −0.095 | 9.08 +0.11 −0.12 | 1.906 +0.020 −0.021 | 30406 +924 −914 | ok, 76 windows |

**All missions on one line:** 76 times over 7.9 yr; T0 2460271.055311 ± 0.000359, P 1.94164034 ± 6.2e-7 d; χ²ᵣ 0.9854, scatter 4.872 min (median error 4.61 min). No flag.

No period stands out in the O − C.

Period change (not significant): 24.49 ± 77.7 ms/yr (ΔBIC 4.231).

![O − C of HATS-76 b](figures/HATS-76_b_oc.svg)

![HATS-76 b folded, TESS](figures/HATS-76_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-76 b subtracted; 117,787 points over 2880.15 d, white noise 26620 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.73581 d | 22230 | 3.97 | 8.068 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 55.08059 d | 22040 | 3.32 | 8.067 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 64.91641 d | 22030 | 3.32 | 8.066 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 86.55521 d | 22270 | 3.97 | 8.066 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 62.67814 d | 20370 | 1.97 | 6.852 | 3 | alias (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

