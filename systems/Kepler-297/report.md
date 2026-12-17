# Kepler-297

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011122894 | 28 | 29 min, 59 s | 758,205 | 2454965 to 2456424 |

## Kepler-297 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 31 | 31 | 9.12 | 0.02872 +0.00036 −0.00032 | 89.89 +0.08 −0.12 | 0.099 +0.101 −0.068 | 50.30 +0.64 −0.79 | 6.024 +0.067 −0.058 | 825 +21 −18 | ok, 31 windows |

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**All missions on one line:** 31 times over 3.9 yr; T0 2455665.078223 ± 0.004740, P 38.86852727 ± 4.3e-4 d; χ²ᵣ 16.97, scatter 36.03 min (median error 9.12 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 1068.8 d, half-amplitude 48.5 ± 2.29 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.22e-13.

![O − C of Kepler-297 b](figures/Kepler-297_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-297 b folded, Kepler](figures/Kepler-297_b_kepler_fold.svg)

## Kepler-297 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 14 | 14 | 1.92 | 0.06533 +0.00054 −0.00058 | 89.45 +0.03 −0.03 | 0.808 +0.015 −0.018 | 84.34 +2.87 −2.50 | 4.709 +0.044 −0.041 | 4268 +71 −76 | ok, 14 windows |

**All missions on one line:** 14 times over 3.7 yr; T0 2455782.209476 ± 0.006890, P 74.92888249 ± 1.2e-3 d; χ²ᵣ 368.4, scatter 35.4 min (median error 1.92 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 1943.5 d, half-amplitude 75.26 ± 5.55 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.000157 (near the sampling: an alias is possible).

![O − C of Kepler-297 c](figures/Kepler-297_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-297 c folded, Kepler](figures/Kepler-297_c_kepler_fold.svg)

## Kepler-297 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 9 | 2.34 | 0.50381 +0.19272 −0.37503 | 89.35 +0.20 −0.08 | 1.427 +0.198 −0.411 | 126.19 +4.14 −2.94 | 4.390 +0.082 −0.093 | 253820 +231332 −237237 | ok, 9 windows |

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 9 times over 3.7 yr; T0 2455657.769902 ± 0.005570, P 150.02236779 ± 1.8e-3 d; χ²ᵣ 105.9, scatter 21.31 min (median error 2.34 min). Flags: excess scatter.

Period change (not significant): 415300 ± 331000 ms/yr (ΔBIC -164.8).

![O − C of Kepler-297 d](figures/Kepler-297_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-297 d folded, Kepler](figures/Kepler-297_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-297 b, Kepler-297 c, Kepler-297 d subtracted; 755,991 points over 1459.46 d, white noise 263.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.822346 d | 69.78 | 0.443 | 6.401 | 272 | alias |
| 20.17339 d | 156.1 | 0.905 | 6.306 | 25 | candidate |
| 0.9111734 d | 47.39 | 0.452 | 6.219 | 543 | candidate |
| 0.5043248 d | 39.47 | 0.347 | 6.115 | 985 | alias (one transit deviates (epoch 2181, -9.0σ; another planet's transit or a gap's edge?)) |
| 29.8257 d | 129 | 1.76 | 5.992 | 41 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

