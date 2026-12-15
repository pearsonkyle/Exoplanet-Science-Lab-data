# Kepler-1678

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003239671 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1678 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 9 | 9 | 15.1 | 0.03316 +0.00093 −0.00091 | 89.78 +0.04 −0.04 | 0.543 +0.073 −0.088 | 142.21 +7.83 −7.63 | 6.975 +0.150 −0.150 | 1100 +62 −60 | ok, 9 windows |

**All missions on one line:** 9 times over 3.2 yr; T0 2455687.980203 ± 0.003110, P 147.97372162 ± 1.4e-3 d; χ²ᵣ 0.7295, scatter 13.5 min (median error 15.1 min). No flag.

Period change (not significant): 15490 ± 242000 ms/yr (ΔBIC 2.193).

![O − C of Kepler-1678 b](figures/Kepler-1678_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1678 b folded, Kepler](figures/Kepler-1678_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1678 b subtracted; 64,611 points over 1459.45 d, white noise 400.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.2352 d | 318.1 | 2.29 | 5.904 | 16 | candidate |
| 6.760551 d | 160 | 0.654 | 5.811 | 0 |  (0 transits with data) |
| 18.79321 d | 209.7 | 0.998 | 5.762 | 2 | candidate |
| 13.52113 d | 191.8 | 0.894 | 5.686 | 0 |  (0 transits with data) |
| 8.16016 d | 159.4 | 0.76 | 5.587 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

