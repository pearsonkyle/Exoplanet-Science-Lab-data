# Kepler-952

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006504954 | 15 | 29 min, 59 s | 217,284 | 2454965 to 2456391 |

## Kepler-952 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 9 | 2.35 | 0.07193 +0.00071 −0.00073 | 89.63 +0.03 −0.03 | 0.749 +0.025 −0.028 | 117.18 +4.20 −4.29 | 6.523 +0.066 −0.062 | 5174 +103 −104 | ok, 9 windows |

**All missions on one line:** 9 times over 3.6 yr; T0 2455759.184750 ± 0.005800, P 130.35442727 ± 1.7e-3 d; χ²ᵣ 128.5, scatter 23.94 min (median error 2.35 min). Flags: excess scatter.

Period change (not significant): -91720 ± 299000 ms/yr (ΔBIC -9.879).

![O − C of Kepler-952 b](figures/Kepler-952_b_oc.svg)

**Velocities:** no velocities.

![Kepler-952 b folded, Kepler](figures/Kepler-952_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-952 b subtracted; 216,753 points over 1426.41 d, white noise 370.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.17851 d | 366.7 | 1.34 | 6.05 | 14 | candidate |
| 76.41294 d | 307.4 | 1.76 | 5.55 | 16 | candidate |
| 15.79379 d | 139.2 | 1.94 | 5.177 | 61 | alias |
| 27.86338 d | 202.5 | 1.54 | 5.051 | 33 | alias |
| 50.08266 d | 243.9 | 1.64 | 4.888 | 21 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

