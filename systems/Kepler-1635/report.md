# Kepler-1635

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009141355 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1635 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 3 | 3 | 20.3 | 0.03207 +0.00145 −0.00130 | 89.92 +0.04 −0.03 | 0.378 +0.137 −0.191 | 280.85 +13.81 −13.90 | 12.205 +0.536 −0.567 | 1029 +95 −82 | ok, 3 windows |

**All missions on one line:** 3 times over 2.6 yr; T0 2455725.128050 ± 0.009510, P 469.61856148 ± 1.2e-2 d; χ²ᵣ 0.07448, scatter 3.887 min (median error 20.3 min). No flag.

![O − C of Kepler-1635 b](figures/Kepler-1635_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1635 b folded, Kepler](figures/Kepler-1635_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1635 b subtracted; 64,566 points over 1459.45 d, white noise 475.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.530996 d | 161.1 | 1.09 | 5.501 | 55 | candidate |
| 8.172776 d | 138.4 | 1.37 | 5.454 | 127 | candidate |
| 33.90165 d | 233.2 | 1.88 | 5.332 | 39 | candidate |
| 10.1493 d | 184.6 | 0.869 | 5.22 | 0 |  (0 transits with data) |
| 18.47451 d | 212.3 | 1.15 | 5.139 | 24 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

