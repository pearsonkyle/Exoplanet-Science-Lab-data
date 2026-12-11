# HATS-45

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 4616072 | 6 | 2 min | 93,115 | 2458468 to 2461345 |

## HATS-45 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | 33 | 3.74 | 0.10483 +0.00136 −0.00155 | 85.68 +0.44 −0.41 | 0.685 +0.035 −0.043 | 9.10 +0.41 −0.36 | 3.055 +0.054 −0.049 | 10990 +287 −322 | ok, 33 windows |

**All missions on one line:** 33 times over 7.9 yr; T0 2459905.412249 ± 0.000447, P 4.18761943 ± 1.6e-6 d; χ²ᵣ 0.8142, scatter 3.458 min (median error 3.74 min). No flag.

No period stands out in the O − C.

Period change (not significant): 54.02 ± 162 ms/yr (ΔBIC 3.386).

![O − C of HATS-45 b](figures/HATS-45_b_oc.svg)

![HATS-45 b folded, TESS](figures/HATS-45_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-45 b subtracted; 92,508 points over 2876.97 d, white noise 5997 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.01033 d | 4371 | 1.77 | 6.695 | 2 | untested (single event: one transit carries 61% of the SNR²) |
| 82.06794 d | 4371 | 1.77 | 6.695 | 2 | untested (single event: one transit carries 61% of the SNR²) |
| 75.41378 d | 4369 | 1.77 | 6.693 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 84.55485 d | 4369 | 1.77 | 6.693 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 96.21759 d | 4369 | 1.77 | 6.692 | 2 | untested (single event: one transit carries 61% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

