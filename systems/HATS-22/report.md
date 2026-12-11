# HATS-22

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14661418 | 6 | 2 min | 95,531 | 2458572 to 2461125 |

## HATS-22 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | 28 | 1.11 | 0.13997 +0.00207 −0.00240 | 88.11 +0.28 −0.23 | 0.487 +0.047 −0.061 | 15.80 +0.43 −0.38 | 2.205 +0.017 −0.017 | 19591 +584 −665 | ok, 28 windows |

**All missions on one line:** 28 times over 7.0 yr; T0 2460200.363356 ± 0.000146, P 4.72282043 ± 7.6e-7 d; χ²ᵣ 0.5423, scatter 0.7962 min (median error 1.11 min). No flag.

No period stands out in the O − C.

Period change (not significant): 98.24 ± 71.5 ms/yr (ΔBIC 1.444).

![O − C of HATS-22 b](figures/HATS-22_b_oc.svg)

![HATS-22 b folded, TESS](figures/HATS-22_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-22 b subtracted; 95,158 points over 2552.78 d, white noise 4184 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.89224 d | 3038 | 0.995 | 6.038 | 3 | candidate |
| 93.21338 d | 3414 | 1.1 | 5.879 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 86.78487 d | 3414 | 1.1 | 5.879 | 2 | alias (single event: one transit carries 57% of the SNR²) |
| 34.52503 d | 2001 | 1.19 | 5.653 | 5 | candidate |
| 5.11743 d | 1176 | 0.551 | 5.354 | 28 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

