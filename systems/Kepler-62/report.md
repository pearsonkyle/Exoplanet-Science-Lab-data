# Kepler-62

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009002278 | 32 | 29 min, 59 s | 1,144,113 | 2454965 to 2456391 |

## Kepler-62 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 201 | folded (SNR 58.1) | — | 0.01875 +0.00032 −0.00032 | 88.32 +0.25 −0.23 | 0.496 +0.048 −0.060 | 16.92 +0.58 −0.54 | 2.299 +0.024 −0.022 | 352 +12 −12 | ok, 86 windows |

Kepler: too shallow to time transit by transit; all 216 transits folded at one period: T0 2455678.28046 ± 0.00205, P 5.7148875 ± 0.0000285 d, 342 ppm in the fold.

Kepler fit: 86 of 172 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-62 b folded, Kepler](figures/Kepler-62_b_kepler_fold.svg)

## Kepler-62 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 93 | folded (SNR 7.74) | — | 0.00728 +0.00050 −0.00048 | 89.49 +0.36 −0.39 | 0.252 +0.185 −0.180 | 28.06 +1.07 −0.88 | 3.262 +0.179 −0.197 | 53 +7 −7 | ok, 92 windows |

Kepler: too shallow to time transit by transit; all 102 transits folded at one period: T0 2455676.82593 ± 0.00458, P 12.4417171 ± 0.000138 d, 52 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-62 c folded, Kepler](figures/Kepler-62_c_kepler_fold.svg)

## Kepler-62 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 62 | 62 | 4.21 | 0.02940 +0.00034 −0.00032 | 88.97 +0.08 −0.07 | 0.653 +0.026 −0.028 | 36.51 +1.19 −1.10 | 3.023 +0.027 −0.023 | 864 +20 −19 | ok, 62 windows |

**All missions on one line:** 62 times over 3.8 yr; T0 2455740.374925 ± 0.000400, P 18.16404862 ± 1.9e-5 d; χ²ᵣ 1.444, scatter 6.117 min (median error 4.21 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1261 ± 3090 ms/yr (ΔBIC 3.887).

![O − C of Kepler-62 d](figures/Kepler-62_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-62 d folded, Kepler](figures/Kepler-62_d_kepler_fold.svg)

## Kepler-62 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 10 | 10 | 7.43 | 0.02407 +0.00047 −0.00046 | 89.90 +0.06 −0.05 | 0.229 +0.107 −0.139 | 130.79 +3.07 −4.01 | 7.115 +0.105 −0.083 | 580 +23 −22 | ok, 10 windows |

**All missions on one line:** 10 times over 3.7 yr; T0 2455717.726221 ± 0.001490, P 122.38610324 ± 4.4e-4 d; χ²ᵣ 0.8939, scatter 6.398 min (median error 7.43 min). No flag.

No period stands out in the O − C.

Period change (not significant): -149700 ± 71700 ms/yr (ΔBIC -2.052).

![O − C of Kepler-62 e](figures/Kepler-62_e_oc.svg)

**Velocities:** no useful velocities.

![Kepler-62 e folded, Kepler](figures/Kepler-62_e_kepler_fold.svg)

## Kepler-62 f

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 11.8 | 0.02168 +0.00093 −0.00084 | 89.84 +0.02 −0.02 | 0.609 +0.042 −0.056 | 219.19 +7.71 −7.10 | 7.657 +0.234 −0.240 | 470 +41 −36 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Velocities:** no useful velocities.

![Kepler-62 f folded, Kepler](figures/Kepler-62_f_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-62 b, Kepler-62 c, Kepler-62 d, Kepler-62 e, Kepler-62 f subtracted; 1,140,877 points over 1426.42 d, white noise 780.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.61492 d | 170.3 | 2.99 | 7.728 | 10 | threshold (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 6.3) |
| 46.62335 d | 155.8 | 1.52 | 7.596 | 25 | threshold (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 15, 6.8σ; another planet's transit or a gap's edge?)) |
| 57.67013 d | 152.9 | 1.69 | 6.822 | 18 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 15, 6.3σ; another planet's transit or a gap's edge?)) |
| 71.68973 d | 148.9 | 1.82 | 6.787 | 18 | alias (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 10, 6.2σ; another planet's transit or a gap's edge?)) |
| 53.85702 d | 144.6 | 1.51 | 6.62 | 22 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 16, 8.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

