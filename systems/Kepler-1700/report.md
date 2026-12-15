# Kepler-1700

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009009953 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1700 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 5 | 18.6 | 0.01915 +0.00058 −0.00055 | 89.92 +0.06 −0.06 | 0.225 +0.151 −0.149 | 154.99 +5.10 −6.28 | 11.426 +0.317 −0.449 | 367 +23 −21 | ok, 5 windows |

**All missions on one line:** 5 times over 3.2 yr; T0 2455746.546329 ± 0.011000, P 234.23933052 ± 6.1e-3 d; χ²ᵣ 3.707, scatter 27.2 min (median error 18.6 min). No flag.

![O − C of Kepler-1700 b](figures/Kepler-1700_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1700 b folded, Kepler](figures/Kepler-1700_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1700 b subtracted; 64,585 points over 1459.45 d, white noise 142.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.84813 d | 80.74 | 1.56 | 6.158 | 46 | candidate |
| 2.393769 d | 40.95 | 0.534 | 6.112 | 0 |  (0 transits with data) |
| 45.1016 d | 77.41 | 2.85 | 5.914 | 27 | candidate |
| 1.195675 d | 41.19 | 0.238 | 5.846 | 0 |  (0 transits with data) |
| 32.28555 d | 61.42 | 2.83 | 5.823 | 42 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

