# Kepler-767

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr002853093 | 16 | 29 min, 59 s | 105,541 | 2454965 to 2456424 |

## Kepler-767 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 9 | 3.68 | 0.07070 +0.00128 −0.00125 | 89.77 +0.02 −0.02 | 0.829 +0.020 −0.025 | 203.28 +12.13 −10.42 | 4.110 +0.096 −0.088 | 4998 +182 −176 | ok, 9 windows |

**All missions on one line:** 9 times over 3.5 yr; T0 2455677.112407 ± 0.000826, P 161.52799877 ± 3.2e-4 d; χ²ᵣ 0.5835, scatter 2.487 min (median error 3.68 min). No flag.

Period change (not significant): -28080 ± 54800 ms/yr (ΔBIC 1.935).

![O − C of Kepler-767 b](figures/Kepler-767_b_oc.svg)

**Velocities:** no velocities.

![Kepler-767 b folded, Kepler](figures/Kepler-767_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-767 b subtracted; 105,223 points over 1459.45 d, white noise 555.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.06277 d | 318.7 | 1.15 | 5.835 | 19 | candidate |
| 64.78734 d | 332.4 | 2.52 | 5.733 | 22 | alias |
| 5.130833 d | 228.6 | 0.444 | 5.547 | 6 | alias |
| 13.09339 d | 241.9 | 1.02 | 5.388 | 12 | candidate |
| 2.664243 d | 178.9 | 0.351 | 5.332 | 11 | alias (one transit deviates (epoch 333, 4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

