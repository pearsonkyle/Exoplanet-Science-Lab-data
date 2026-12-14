# Kepler-1341

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008210018 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1341 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 11 | 11 | 15 | 0.03249 +0.00092 −0.00091 | 89.88 +0.07 −0.05 | 0.300 +0.114 −0.177 | 139.22 +4.66 −4.75 | 7.195 +0.162 −0.163 | 1056 +61 −58 | ok, 11 windows |

**All missions on one line:** 11 times over 3.6 yr; T0 2455756.374421 ± 0.003650, P 132.99519003 ± 1.2e-3 d; χ²ᵣ 1.779, scatter 18.46 min (median error 15 min). No flag.

No period stands out in the O − C.

Period change (not significant): 308500 ± 218000 ms/yr (ΔBIC -1.161).

![O − C of Kepler-1341 b](figures/Kepler-1341_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1341 b folded, Kepler](figures/Kepler-1341_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1341 b subtracted; 64,583 points over 1459.45 d, white noise 451 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.60213 d | 474.2 | 1.35 | 6.568 | 14 | candidate |
| 20.70405 d | 311.5 | 0.895 | 6.553 | 0 |  (0 transits with data) |
| 28.93081 d | 216.8 | 2.36 | 6.357 | 45 | candidate |
| 44.01219 d | 313.1 | 1.66 | 6.253 | 30 | alias |
| 4.836437 d | 125 | 1.11 | 6.118 | 73 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

