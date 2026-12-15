# Kepler-1750

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr011030711 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1750 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 6 | 6 | 7.44 | 0.04510 +0.00101 −0.00087 | 89.89 +0.07 −0.09 | 0.303 +0.188 −0.200 | 157.19 +6.55 −12.96 | 10.019 +0.143 −0.112 | 2034 +92 −77 | ok, 6 windows |

**All missions on one line:** 6 times over 2.8 yr; T0 2455497.566502 ± 0.004530, P 205.91216708 ± 2.6e-3 d; χ²ᵣ 6.013, scatter 14.59 min (median error 7.44 min). Flags: excess scatter.

![O − C of Kepler-1750 b](figures/Kepler-1750_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1750 b folded, Kepler](figures/Kepler-1750_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1750 b subtracted; 64,566 points over 1459.45 d, white noise 439.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.61472 d | 159.7 | 1.4 | 5.845 | 95 | candidate |
| 24.73313 d | 197.8 | 1.65 | 5.496 | 55 | candidate |
| 70.09418 d | 307.2 | 2.15 | 5.485 | 18 | candidate |
| 60.50438 d | 285.4 | 2.05 | 5.483 | 21 | candidate |
| 1.379932 d | 117.7 | 0.271 | 5.479 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

