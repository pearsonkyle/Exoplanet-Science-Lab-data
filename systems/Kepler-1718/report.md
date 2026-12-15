# Kepler-1718

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007364176 | 16 | 29 min, 59 s | 86,458 | 2454965 to 2456424 |

## Kepler-1718 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 10 | 10 | 5.1 | 0.02375 +0.00030 −0.00031 | 89.85 +0.08 −0.07 | 0.297 +0.118 −0.162 | 115.18 +3.88 −5.19 | 8.790 +0.066 −0.068 | 564 +14 −15 | ok, 10 windows |

**All missions on one line:** 10 times over 3.7 yr; T0 2455699.872992 ± 0.001080, P 135.18810491 ± 3.4e-4 d; χ²ᵣ 0.7686, scatter 3.738 min (median error 5.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): -24160 ± 57700 ms/yr (ΔBIC 2.127).

![O − C of Kepler-1718 b](figures/Kepler-1718_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1718 b folded, Kepler](figures/Kepler-1718_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1718 b subtracted; 86,165 points over 1459.45 d, white noise 93.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.67214 d | 60.43 | 0.966 | 5.731 | 1 |  (1 transit with data) |
| 12.32868 d | 30.81 | 1.86 | 5.716 | 101 | alias |
| 47.72503 d | 72.91 | 1.34 | 5.669 | 17 | candidate |
| 4.887389 d | 17.63 | 2.14 | 5.526 | 253 | candidate |
| 41.05 d | 68.43 | 1.17 | 5.313 | 14 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

