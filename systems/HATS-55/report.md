# HATS-55

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 114299824 | 6 | 30 min, 2 min | 81,313 | 2458492 to 2461345 |

## HATS-55 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | 30 | 3.81 | 0.13965 +0.00138 −0.00129 | 86.12 +0.12 −0.10 | 0.700 +0.014 −0.016 | 10.35 +0.11 −0.11 | 2.800 +0.029 −0.030 | 19503 +388 −359 | ok, 30 windows |

**All missions on one line:** 30 times over 7.8 yr; T0 2460604.112845 ± 0.000492, P 4.20419937 ± 2.5e-6 d; χ²ᵣ 1.144, scatter 4.722 min (median error 3.81 min). No flag.

No period stands out in the O − C.

Period change (not significant): 341.9 ± 228 ms/yr (ΔBIC 0.822).

![O − C of HATS-55 b](figures/HATS-55_b_oc.svg)

![HATS-55 b folded, TESS](figures/HATS-55_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-55 b subtracted; 80,689 points over 2853.58 d, white noise 9929 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.70786 d | 4159 | 8.46 | 7.154 | 2 | untested (single event: one transit carries 61% of the SNR²) |
| 83.74438 d | 4159 | 8.46 | 7.154 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 78.81824 d | 4159 | 8.46 | 7.154 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 70.52158 d | 4159 | 8.46 | 7.154 | 2 | alias (single event: one transit carries 61% of the SNR²) |
| 49.6263 d | 3557 | 8.46 | 6.909 | 3 | alias (single event: one transit carries 59% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

