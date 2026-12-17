# Kepler-439

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008142787 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-439 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 8 | 8 | 20.3 | 0.02437 +0.00075 −0.00074 | 89.89 +0.07 −0.06 | 0.268 +0.130 −0.174 | 136.44 +4.08 −5.04 | 9.811 +0.272 −0.265 | 594 +37 −36 | ok, 8 windows |

**All missions on one line:** 8 times over 3.4 yr; T0 2455577.536797 ± 0.005560, P 178.13990314 ± 2.3e-3 d; χ²ᵣ 1.425, scatter 22.82 min (median error 20.3 min). No flag.

Period change (not significant): 34710 ± 426000 ms/yr (ΔBIC 2.07).

![O − C of Kepler-439 b](figures/Kepler-439_b_oc.svg)

**Velocities:** no velocities.

![Kepler-439 b folded, Kepler](figures/Kepler-439_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-439 b subtracted; 64,567 points over 1459.45 d, white noise 320.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.76029 d | 168.6 | 0.585 | 5.498 | 0 |  (0 transits with data) |
| 2.886344 d | 82.75 | 0.592 | 5.35 | 0 |  (0 transits with data) |
| 2.018725 d | 86.86 | 0.375 | 5.318 | 0 |  (0 transits with data) |
| 2.178823 d | 54.25 | 0.987 | 5.208 | 9 | candidate |
| 13.69075 d | 81.11 | 2.84 | 5.205 | 94 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

