# HATS-24

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 380589029 | 9 | 2 min | 147,556 | 2458654 to 2461205 |

## HATS-24 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 157 | 157 | 1.27 | 0.13116 +0.00063 −0.00079 | 84.63 +0.59 −0.49 | 0.418 +0.030 −0.040 | 4.47 +0.07 −0.07 | 2.459 +0.012 −0.012 | 17204 +166 −206 | ok, 79 windows |

TESS fit: 79 of 157 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 157 times over 7.0 yr; T0 2460438.034527 ± 0.000071, P 1.34849669 ± 1.0e-7 d; χ²ᵣ 0.7586, scatter 1.225 min (median error 1.27 min). No flag.

No period stands out in the O − C.

Period change (not significant): 4.908 ± 11.3 ms/yr (ΔBIC 4.868).

![O − C of HATS-24 b](figures/HATS-24_b_oc.svg)

![HATS-24 b folded, TESS](figures/HATS-24_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-24 b subtracted; 146,929 points over 2550.6 d, white noise 4323 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.348507 d | 405.2 | 4.75 | 11.54 | 161 | residue (inconsistent depths: χ²/dof 2.4) |
| 2.69698 d | 497.4 | 4.62 | 9.907 | 82 | residue (inconsistent depths: χ²/dof 2.2) |
| 4.045428 d | 576.9 | 4.98 | 9.712 | 53 | residue (one transit deviates (epoch 607, 5.4σ; another planet's transit or a gap's edge?)) |
| 99.00467 d | 2889 | 9.09 | 9.092 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 85.80285 d | 3329 | 5.03 | 8.85 | 2 | alias (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

