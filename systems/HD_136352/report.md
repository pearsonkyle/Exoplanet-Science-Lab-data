# HD 136352

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 136916387 | 5 | 2 min | 82,782 | 2458628 to 2461177 |

## HD 136352 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | 10 | 4.63 | 0.01458 +0.00018 −0.00018 | 88.45 +0.14 −0.13 | 0.526 +0.031 −0.036 | 19.47 +0.45 −0.46 | 3.944 +0.025 −0.023 | 212 +5 −5 | ok, 10 windows |

**All missions on one line:** 10 times over 6.9 yr; T0 2460032.686664 ± 0.000574, P 11.57783250 ± 9.4e-6 d; χ²ᵣ 0.7958, scatter 5.617 min (median error 4.63 min). No flag.

No period stands out in the O − C.

Period change (not significant): -412 ± 775 ms/yr (ΔBIC 2.02).

![O − C of HD 136352 b](figures/HD_136352_b_oc.svg)

![HD 136352 b folded, TESS](figures/HD_136352_b_tess_fold.svg)

## HD 136352 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 1.07 | 0.02456 +0.00033 −0.00031 | 88.57 +0.04 −0.04 | 0.869 +0.007 −0.007 | 34.73 +0.76 −0.73 | 3.295 +0.026 −0.024 | 603 +16 −15 | ok, 5 windows |

**All missions on one line:** 5 times over 6.9 yr; T0 2460058.093919 ± 0.000407, P 27.59211476 ± 1.3e-5 d; χ²ᵣ 1.307, scatter 1.009 min (median error 1.07 min). No flag.

![O − C of HD 136352 c](figures/HD_136352_c_oc.svg)

![HD 136352 c folded, TESS](figures/HD_136352_c_tess_fold.svg)

## HD 136352 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 1.16 | 0.02097 +0.00022 −0.00020 | 89.78 +0.06 −0.05 | 0.329 +0.062 −0.081 | 86.24 +2.22 −2.05 | 9.166 +0.047 −0.044 | 440 +9 −8 | ok, 1 window |

**Timing:** no transit could be timed one by one.

![HD 136352 d folded, TESS](figures/HD_136352_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 136352 b, HD 136352 c, HD 136352 d subtracted; 82,369 points over 2548.96 d, white noise 147.5 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.09. Listed: 48.05516 d (252.3 ppm, SNR 11.1, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.05516 d | 252.3 | 1.36 | 11.1 | 2 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 0, 2.9σ; another planet's transit or a gap's edge?)) |
| 72.08294 d | 211.2 | 1.48 | 10.29 | 3 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 51.48783 d | 211.1 | 1.47 | 10.28 | 3 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 60.06913 d | 211.1 | 1.47 | 10.28 | 3 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, 3.7σ; another planet's transit or a gap's edge?)) |
| 68.65023 d | 190.2 | 1.36 | 10.2 | 3 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 0, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

