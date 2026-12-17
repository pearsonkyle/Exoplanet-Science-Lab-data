# Kepler-545

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr005444548 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-545 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 98 | 96 | 9.14 | 0.02312 +0.00032 −0.00033 | 89.33 +0.40 −0.33 | 0.264 +0.118 −0.154 | 22.59 +0.62 −0.92 | 4.427 +0.047 −0.045 | 534 +15 −15 | ok, 96 windows |

**All missions on one line:** 96 times over 3.9 yr; T0 2455661.738974 ± 0.000762, P 13.24932333 ± 2.4e-5 d; χ²ᵣ 1.474, scatter 12.3 min (median error 9.14 min). No flag.

No period stands out in the O − C.

Period change (not significant): 3727 ± 4120 ms/yr (ΔBIC 3.357).

![O − C of Kepler-545 b](figures/Kepler-545_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-545 b folded, Kepler](figures/Kepler-545_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-545 b subtracted; 64,555 points over 1459.45 d, white noise 180.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5578422 d | 29.71 | 0.341 | 5.9 | 0 |  (0 transits with data) |
| 9.199817 d | 69.41 | 1.01 | 5.763 | 5 | candidate |
| 2.012567 d | 41.25 | 0.606 | 5.731 | 0 |  (0 transits with data) |
| 8.237815 d | 46.98 | 1.94 | 5.631 | 152 | candidate |
| 6.050801 d | 55.01 | 0.948 | 5.497 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

