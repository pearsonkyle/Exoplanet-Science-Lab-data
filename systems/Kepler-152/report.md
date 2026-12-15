# Kepler-152

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006508221 | 18 | 29 min, 59 s | 327,057 | 2454965 to 2456424 |

## Kepler-152 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 57 | 57 | 3.71 | 0.03637 +0.00048 −0.00051 | 89.50 +0.25 −0.17 | 0.320 +0.095 −0.154 | 36.76 +1.40 −1.40 | 3.729 +0.032 −0.030 | 1323 +36 −37 | ok, 57 windows |

**All missions on one line:** 57 times over 3.9 yr; T0 2455637.913554 ± 0.000324, P 18.20796107 ± 1.6e-5 d; χ²ᵣ 0.8746, scatter 3.717 min (median error 3.71 min). No flag.

No period stands out in the O − C.

Period change (not significant): 16.9 ± 2740 ms/yr (ΔBIC 4.043).

![O − C of Kepler-152 b](figures/Kepler-152_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-152 b folded, Kepler](figures/Kepler-152_b_kepler_fold.svg)

## Kepler-152 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | 13 | 5.51 | 0.03441 +0.00064 −0.00065 | 89.56 +0.02 −0.03 | 0.802 +0.019 −0.020 | 104.92 +3.66 −3.85 | 4.195 +0.088 −0.080 | 1184 +44 −45 | ok, 13 windows |

**All missions on one line:** 13 times over 3.9 yr; T0 2455604.566536 ± 0.001060, P 88.25544990 ± 2.4e-4 d; χ²ᵣ 1.03, scatter 5.627 min (median error 5.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): 27500 ± 41900 ms/yr (ΔBIC 2.121).

![O − C of Kepler-152 c](figures/Kepler-152_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-152 c folded, Kepler](figures/Kepler-152_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-152 b, Kepler-152 c subtracted; 326,200 points over 1459.45 d, white noise 203.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.74773 d | 99.18 | 1.66 | 8.664 | 112 | threshold |
| 85.19536 d | 280.8 | 1.34 | 7.557 | 11 | unstable (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 10.1) |
| 49.34093 d | 193.1 | 1.43 | 7.085 | 22 | alias (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 17, 9.4σ; another planet's transit or a gap's edge?)) |
| 19.4956 d | 136.7 | 1.13 | 6.955 | 24 | alias |
| 72.34572 d | 199.1 | 2.16 | 6.946 | 14 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 13, 6.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

