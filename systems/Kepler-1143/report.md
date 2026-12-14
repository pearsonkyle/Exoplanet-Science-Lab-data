# Kepler-1143

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004142847 | 17 | 29 min | 64,799 | 2454965 to 2456424 |

## Kepler-1143 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 457 | folded (SNR 22.7) | — | — | — | — | — | — | — | no windows, 0 windows |

Kepler: too shallow to time transit by transit; all 498 transits folded at one period: T0 2455693.15681 ± 0.00138, P 2.8889209 ± 0.00000947 d, 330 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Kepler-1143 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 11.5 | 0.03800 +0.00121 −0.00108 | 89.87 +0.06 −0.05 | 0.415 +0.122 −0.190 | 183.54 +11.44 −12.35 | 8.335 +0.209 −0.197 | 1444 +94 −81 | ok, 6 windows |

**All missions on one line:** 6 times over 3.5 yr; T0 2455765.617002 ± 0.004910, P 210.62982879 ± 2.1e-3 d; χ²ᵣ 2.474, scatter 15.48 min (median error 11.5 min). No flag.

![O − C of Kepler-1143 c](figures/Kepler-1143_c_oc.svg)

![Kepler-1143 c folded, Kepler](figures/Kepler-1143_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1143 b, Kepler-1143 c subtracted; 64,614 points over 1459.45 d, white noise 486.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.48728 d | 369.6 | 2.21 | 6.236 | 19 | candidate |
| 12.57663 d | 207.3 | 1.26 | 6.127 | 60 | candidate |
| 2.419497 d | 108.2 | 0.792 | 5.705 | 0 |  (0 transits with data) |
| 2.972499 d | 65.2 | 2.35 | 5.458 | 449 | unstable |
| 1.967188 d | 114.5 | 0.512 | 5.431 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

