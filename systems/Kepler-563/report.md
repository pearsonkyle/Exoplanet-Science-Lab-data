# Kepler-563

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009589524 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-563 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 58 | 58 | 5.47 | 0.03968 +0.00056 −0.00056 | 88.94 +0.08 −0.08 | 0.731 +0.026 −0.031 | 39.64 +1.59 −1.56 | 3.164 +0.047 −0.046 | 1575 +44 −44 | ok, 58 windows |

**All missions on one line:** 58 times over 3.9 yr; T0 2455673.126885 ± 0.000475, P 22.18430843 ± 2.5e-5 d; χ²ᵣ 0.8787, scatter 5.564 min (median error 5.47 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1461 ± 4110 ms/yr (ΔBIC 3.934).

![O − C of Kepler-563 b](figures/Kepler-563_b_oc.svg)

**Velocities:** no velocities.

![Kepler-563 b folded, Kepler](figures/Kepler-563_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-563 b subtracted; 64,575 points over 1459.45 d, white noise 287.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.02248 d | 137 | 1.05 | 5.641 | 8 | candidate |
| 13.89251 d | 111.5 | 1.3 | 5.609 | 60 | candidate |
| 4.824751 d | 71.58 | 1.06 | 5.567 | 49 | candidate |
| 14.55168 d | 122.8 | 1.04 | 5.47 | 10 | candidate |
| 18.57501 d | 97.66 | 2.17 | 5.439 | 71 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

