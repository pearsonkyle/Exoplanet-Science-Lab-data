# Kepler-841

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011177707 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-841 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | 8 | 4.74 | 0.06963 +0.00284 −0.00237 | 89.59 +0.03 −0.03 | 0.892 +0.016 −0.017 | 125.94 +6.40 −6.69 | 4.457 +0.143 −0.112 | 4848 +403 −324 | ok, 8 windows |

**All missions on one line:** 8 times over 3.4 yr; T0 2455605.694221 ± 0.001520, P 124.41988400 ± 4.4e-4 d; χ²ᵣ 1.666, scatter 5.268 min (median error 4.74 min). No flag.

Period change (not significant): 69750 ± 85100 ms/yr (ΔBIC 0.9596).

![O − C of Kepler-841 b](figures/Kepler-841_b_oc.svg)

**Velocities:** no velocities.

![Kepler-841 b folded, Kepler](figures/Kepler-841_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-841 b subtracted; 51,340 points over 1459.45 d, white noise 640.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.551935 d | 314.3 | 0.481 | 5.796 | 0 |  (0 transits with data) |
| 10.07958 d | 351.9 | 0.703 | 5.788 | 0 |  (0 transits with data) |
| 36.51621 d | 375.7 | 2.03 | 5.602 | 29 | candidate |
| 48.53843 d | 505.4 | 1.67 | 5.593 | 20 | candidate |
| 8.076391 d | 220.5 | 1.34 | 5.58 | 89 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

