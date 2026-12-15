# Kepler-1519

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011518142 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1519 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 3.84 | 0.06808 +0.00077 −0.00091 | 89.64 +0.04 −0.04 | 0.618 +0.040 −0.050 | 97.04 +4.19 −3.78 | 16.510 +0.130 −0.118 | 4635 +105 −123 | ok, 6 windows |

**All missions on one line:** 6 times over 3.3 yr; T0 2455889.538064 ± 0.004790, P 240.79968398 ± 2.8e-3 d; χ²ᵣ 19.61, scatter 12.71 min (median error 3.84 min). Flags: excess scatter.

![O − C of Kepler-1519 b](figures/Kepler-1519_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1519 b folded, Kepler](figures/Kepler-1519_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1519 b subtracted; 64,552 points over 1459.45 d, white noise 336.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.48411 d | 234.4 | 0.641 | 6.051 | 0 |  (0 transits with data) |
| 8.742053 d | 158 | 0.609 | 5.714 | 0 |  (0 transits with data) |
| 1.696458 d | 83.06 | 0.417 | 5.679 | 0 |  (0 transits with data) |
| 12.64092 d | 142.1 | 1.07 | 5.66 | 15 | candidate |
| 5.238054 d | 98.43 | 0.864 | 5.522 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

