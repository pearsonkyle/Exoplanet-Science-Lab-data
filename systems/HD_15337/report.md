# HD 15337

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120896927 | 8 | 2 min | 128,836 | 2458386 to 2461318 |

## HD 15337 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | 33 | 5.67 | 0.01955 +0.00030 −0.00030 | 88.89 +0.48 −0.35 | 0.240 +0.071 −0.102 | 13.14 +0.23 −0.24 | 2.595 +0.021 −0.021 | 382 +12 −12 | ok, not converged, 33 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 33 times over 8.0 yr; T0 2460190.200982 ± 0.000608, P 4.75598970 ± 2.3e-6 d; χ²ᵣ 0.9572, scatter 10.47 min (median error 5.67 min). No flag.

No period stands out in the O − C.

Period change (not significant): -143 ± 329 ms/yr (ΔBIC 3.307).

![O − C of HD 15337 b](figures/HD_15337_b_oc.svg)

![HD 15337 b folded, TESS](figures/HD_15337_b_tess_fold.svg)

## HD 15337 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | 13 | 4.42 | 0.02779 +0.00063 −0.00059 | 88.26 +0.04 −0.05 | 0.858 +0.008 −0.009 | 30.72 +0.53 −0.56 | 2.230 +0.047 −0.042 | 772 +36 −33 | ok, 13 windows |

**All missions on one line:** 13 times over 8.0 yr; T0 2459943.532107 ± 0.005910, P 17.17945200 ± 7.7e-5 d; χ²ᵣ 55.75, scatter 31.92 min (median error 4.42 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1713.4 d, half-amplitude 49.31 ± 8.33 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 8.51e-7 (near the sampling: an alias is possible).

![O − C of HD 15337 c](figures/HD_15337_c_oc.svg)

![HD 15337 c folded, TESS](figures/HD_15337_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 15337 b, HD 15337 c subtracted; 127,599 points over 2932.3 d, white noise 426.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.14126 d | 241.5 | 3.62 | 7.128 | 2 | alias (single event: one transit carries 64% of the SNR²) |
| 71.0685 d | 192.8 | 3.66 | 6.572 | 4 | alias |
| 25.08286 d | 107.2 | 4.17 | 6.251 | 8 | alias (one transit deviates (epoch 103, 3.1σ; another planet's transit or a gap's edge?)) |
| 68.97071 d | 163.9 | 4.33 | 5.997 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 41, -3.3σ; another planet's transit or a gap's edge?)) |
| 64.42564 d | 263 | 2.17 | 5.992 | 4 | alias (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

