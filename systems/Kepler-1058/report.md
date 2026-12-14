# Kepler-1058

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009349482 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1058 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | 12 | 17.1 | 0.03386 +0.00054 −0.00054 | 89.98 +0.01 −0.02 | 0.031 +0.035 −0.022 | 89.73 +0.46 −0.31 | 9.760 +0.034 −0.056 | 1146 +37 −36 | ok, 12 windows |

**All missions on one line:** 12 times over 3.6 yr; T0 2455685.830754 ± 0.003590, P 110.96427960 ± 1.0e-3 d; χ²ᵣ 1.108, scatter 18.18 min (median error 17.1 min). No flag.

No period stands out in the O − C.

Period change (not significant): 8250 ± 157000 ms/yr (ΔBIC 2.482).

![O − C of Kepler-1058 b](figures/Kepler-1058_b_oc.svg)

![Kepler-1058 b folded, Kepler](figures/Kepler-1058_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1058 b subtracted; 64,521 points over 1459.45 d, white noise 474.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.91541 d | 309.2 | 0.722 | 6.149 | 0 |  (0 transits with data) |
| 13.24373 d | 194.3 | 1.19 | 5.705 | 38 | candidate |
| 1.231699 d | 94.07 | 0.443 | 5.571 | 0 |  (0 transits with data) |
| 13.58701 d | 227.9 | 0.83 | 5.556 | 0 |  (0 transits with data) |
| 1.177134 d | 114.3 | 0.263 | 5.318 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

