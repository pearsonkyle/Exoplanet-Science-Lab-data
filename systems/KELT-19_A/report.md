# KELT-19 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 425206121 | 3 | 2 min, 10 min | 33,907 | 2458492 to 2460689 |

## KELT-19 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | 15 | 0.528 | 0.09778 +0.00032 −0.00031 | 86.49 +0.18 −0.20 | 0.501 +0.021 −0.020 | 8.17 +0.10 −0.11 | 4.232 +0.012 −0.013 | 9560 +62 −61 | ok, 15 windows |

**All missions on one line:** 15 times over 6.0 yr; T0 2459540.999499 ± 0.000097, P 4.61173473 ± 4.9e-7 d; χ²ᵣ 0.8061, scatter 0.5199 min (median error 0.528 min). No flag.

No period stands out in the O − C.

Period change (not significant): 15.25 ± 59.5 ms/yr (ΔBIC 2.642).

![O − C of KELT-19 A b](figures/KELT-19_A_b_oc.svg)

![KELT-19 A b folded, TESS](figures/KELT-19_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KELT-19 A b subtracted; 33,778 points over 2197.02 d, white noise 832.9 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 5.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.46287 d | 1032 | 4.2 | 11.28 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 17, -3.0σ; another planet's transit or a gap's edge?)) |
| 36.41658 d | 1032 | 4.2 | 11.28 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 19, -3.0σ; another planet's transit or a gap's edge?)) |
| 23.49457 d | 1032 | 4.2 | 11.28 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 30, -3.0σ; another planet's transit or a gap's edge?)) |
| 38.33324 d | 1032 | 4.2 | 11.28 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 18, -3.0σ; another planet's transit or a gap's edge?)) |
| 42.84303 d | 1032 | 4.2 | 11.28 | 2 | untested (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 16, -3.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

