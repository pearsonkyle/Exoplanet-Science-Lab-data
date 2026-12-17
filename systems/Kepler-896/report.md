# Kepler-896

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr007939330 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-896 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 10 | 8 | 28.3 | 0.03228 +0.00101 −0.00098 | 89.10 +0.11 −0.10 | 0.766 +0.037 −0.044 | 48.63 +3.47 −3.09 | 15.688 +0.386 −0.393 | 1042 +66 −62 | ok, 8 windows |

**All missions on one line:** 8 times over 3.2 yr; T0 2455532.601549 ± 0.006790, P 144.55140859 ± 2.6e-3 d; χ²ᵣ 0.6272, scatter 30.45 min (median error 28.3 min). No flag.

Period change (not significant): 608900 ± 468000 ms/yr (ΔBIC 0.3863).

![O − C of Kepler-896 b](figures/Kepler-896_b_oc.svg)

**Velocities:** no velocities.

![Kepler-896 b folded, Kepler](figures/Kepler-896_b_kepler_fold.svg)

## Kepler-896 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 46 | folded (SNR 13.2) | — | 0.01884 +0.00080 −0.00086 | 87.28 +0.31 −0.32 | 0.801 +0.035 −0.044 | 16.85 +1.21 −1.18 | 8.485 +0.337 −0.396 | 355 +31 −32 | ok, 45 windows |

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455679.59452 ± 0.00712, P 29.5423956 ± 0.000499 d, 286 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-896 c folded, Kepler](figures/Kepler-896_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-896 b, Kepler-896 c subtracted; 64,320 points over 1459.45 d, white noise 515.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.85049 d | 378.2 | 1.24 | 6.584 | 19 | unstable |
| 15.92522 d | 299.5 | 0.879 | 6.235 | 0 |  (0 transits with data) |
| 8.591906 d | 181.4 | 1.16 | 5.816 | 52 | candidate |
| 13.53961 d | 225.1 | 1.1 | 5.607 | 23 | candidate |
| 1.770324 d | 92.65 | 0.812 | 5.481 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

