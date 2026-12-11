# HD 191939

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269701147 | 28 | 2 min | 441,135 | 2458711 to 2460663 |

## HD 191939 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 74 | 73 | 1.62 | 0.03438 +0.00010 −0.00047 | 87.89 +0.12 −0.13 | 0.647 +0.023 −0.023 | 17.66 +0.40 −0.45 | 3.095 +0.009 −0.016 | 1182 +7 −32 | ok, not converged, 73 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 73 times over 5.3 yr; T0 2459647.789499 ± 0.000155, P 8.88032036 ± 2.0e-6 d; χ²ᵣ 1.34, scatter 2.154 min (median error 1.62 min). No flag.

No period stands out in the O − C.

Period change (not significant): 153.2 ± 269 ms/yr (ΔBIC 3.856).

![O − C of HD 191939 b](figures/HD_191939_b_oc.svg)

![HD 191939 b folded, TESS](figures/HD_191939_b_tess_fold.svg)

## HD 191939 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | 23 | 2.22 | 0.03276 +0.00020 −0.00027 | 89.06 +0.04 −0.05 | 0.668 +0.017 −0.019 | 39.36 +0.82 −0.88 | 4.520 +0.023 −0.016 | 1073 +13 −18 | ok, not converged, 23 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 23 times over 5.2 yr; T0 2459697.780404 ± 0.001340, P 28.58029235 ± 5.6e-5 d; χ²ᵣ 16.16, scatter 8.829 min (median error 2.22 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1556.7 d, half-amplitude 11 ± 0.74 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.18e-7 (near the sampling: an alias is possible).

![O − C of HD 191939 c](figures/HD_191939_c_oc.svg)

![HD 191939 c folded, TESS](figures/HD_191939_c_tess_fold.svg)

## HD 191939 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 18 | 3.18 | 0.03074 +0.00024 −0.00026 | 89.39 +0.07 −0.06 | 0.496 +0.040 −0.046 | 47.14 +1.28 −1.15 | 5.569 +0.026 −0.027 | 945 +15 −16 | ok, not converged, 18 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 18 times over 5.3 yr; T0 2459740.698087 ± 0.003100, P 38.35125757 ± 1.7e-4 d; χ²ᵣ 31.1, scatter 18.2 min (median error 3.18 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1642.4 d, half-amplitude 23.1 ± 1.32 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000636 (near the sampling: an alias is possible).

![O − C of HD 191939 d](figures/HD_191939_d_oc.svg)

![HD 191939 d folded, TESS](figures/HD_191939_d_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 191939 b, HD 191939 c, HD 191939 d subtracted; 439,128 points over 1951.42 d, white noise 441.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.93. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.98803 d | 78.64 | 3.91 | 5.529 | 12 | candidate (single event: one transit carries 54% of the SNR²) |
| 36.98677 d | 102.6 | 1.07 | 4.835 | 20 | unstable |
| 69.05911 d | 132.6 | 1.12 | 4.759 | 11 | candidate |
| 70.43914 d | 79.57 | 3.25 | 4.621 | 10 | alias (one transit deviates (epoch 24, 3.9σ; another planet's transit or a gap's edge?)) |
| 79.48875 d | 81.26 | 3.63 | 4.586 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

