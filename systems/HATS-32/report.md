# HATS-32

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 204317710 | 4 | 2 min | 62,496 | 2458354 to 2460933 |

## HATS-32 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | 31 | 4.63 | 0.11194 +0.00224 −0.00207 | 88.12 +1.24 −1.26 | 0.261 +0.157 −0.169 | 8.00 +0.26 −0.39 | 2.908 +0.048 −0.041 | 12531 +506 −459 | ok, 31 windows |

**All missions on one line:** 31 times over 7.1 yr; T0 2459649.801116 ± 0.000734, P 2.81265412 ± 2.1e-6 d; χ²ᵣ 1.674, scatter 6.403 min (median error 4.63 min). No flag.

No period stands out in the O − C.

Period change (not significant): 170.3 ± 197 ms/yr (ΔBIC 2.186).

![O − C of HATS-32 b](figures/HATS-32_b_oc.svg)

![HATS-32 b folded, TESS](figures/HATS-32_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-32 b subtracted; 62,221 points over 2579.19 d, white noise 10450 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 5.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 52.45119 d | 13500 | 0.984 | 8.807 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 40.79537 d | 13500 | 0.984 | 8.804 | 2 | alias (single event: one transit carries 59% of the SNR²) |
| 61.19304 d | 13440 | 0.982 | 8.749 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 45.89478 d | 13440 | 0.982 | 8.749 | 2 | alias (single event: one transit carries 60% of the SNR²) |
| 60.17167 d | 12240 | 1.49 | 8.333 | 2 | alias (single event: one transit carries 78% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

