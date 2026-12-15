# Kepler-1625

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004760478 | 11 | 29 min | 41,989 | 2455185 to 2456424 |

## Kepler-1625 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | 3 | 6.92 | 0.06022 +0.00136 −0.00120 | 89.82 +0.10 −0.09 | 0.360 +0.148 −0.201 | 115.55 +6.08 −8.64 | 18.974 +0.257 −0.239 | 3626 +166 −143 | ok, 3 windows |

**All missions on one line:** 3 times over 2.4 yr; T0 2455756.587563 ± 0.006960, P 287.37824202 ± 5.8e-3 d; χ²ᵣ 5.03, scatter 11.88 min (median error 6.92 min). No flag.

![O − C of Kepler-1625 b](figures/Kepler-1625_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1625 b folded, Kepler](figures/Kepler-1625_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1625 b subtracted; 41,813 points over 1238.54 d, white noise 632.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.039635 d | 273.8 | 0.901 | 5.78 | 0 |  (0 transits with data) |
| 2.152716 d | 179.4 | 0.66 | 5.759 | 0 |  (0 transits with data) |
| 26.49327 d | 306.7 | 2.38 | 5.325 | 32 | candidate |
| 4.979405 d | 197.5 | 0.986 | 5.111 | 1 |  (1 transit with data) |
| 5.373224 d | 181.5 | 1.3 | 5.077 | 90 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

