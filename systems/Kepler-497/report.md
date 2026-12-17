# Kepler-497

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003847907 | 18 | 29 min, 59 s | 228,954 | 2454965 to 2456424 |

## Kepler-497 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 337 | 337 | 2.95 | 0.05299 +0.00070 −0.00132 | 84.90 +1.06 −0.55 | 0.668 +0.038 −0.092 | 7.51 +0.67 −0.35 | 2.981 +0.023 −0.034 | 2808 +75 −138 | ok, not converged, 337 windows |

Kepler fit: Short cadence binned to 300 s in 33 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 337 times over 4.0 yr; T0 2455689.721441 ± 0.000111, P 3.57320276 ± 9.4e-7 d; χ²ᵣ 1.062, scatter 3.155 min (median error 2.95 min). No flag.

No period stands out in the O − C.

Period change (not significant): -26.82 ± 153 ms/yr (ΔBIC 5.788).

![O − C of Kepler-497 b](figures/Kepler-497_b_oc.svg)

**Velocities:** no velocities.

![Kepler-497 b folded, Kepler](figures/Kepler-497_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-497 b subtracted; 228,395 points over 1459.45 d, white noise 322.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.567575 d | 19 | 3.41 | 6.721 | 2204 | alias |
| 0.5432153 d | 29.27 | 1.28 | 6.476 | 1446 | alias |
| 1.212607 d | 43.43 | 1.24 | 6.306 | 581 | alias |
| 2.790252 d | 98.08 | 0.536 | 6.157 | 43 | alias |
| 2.086014 d | 45.46 | 1.82 | 6.126 | 589 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

