# Kepler-498

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008491277 | 18 | 29 min, 59 s | 227,617 | 2454965 to 2456424 |

## Kepler-498 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 127 | 123 | 9.52 | 0.02563 +0.00037 −0.00033 | 89.19 +0.54 −0.46 | 0.227 +0.117 −0.148 | 15.89 +0.35 −0.53 | 4.620 +0.047 −0.040 | 657 +19 −17 | ok, 123 windows |

Kepler fit: Short cadence binned to 300 s in 12 windows (the model integrates over the longer exposure).

**All missions on one line:** 123 times over 3.9 yr; T0 2455695.831000 ± 0.000657, P 9.61374563 ± 1.5e-5 d; χ²ᵣ 1.347, scatter 11.56 min (median error 9.52 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1446 ± 2420 ms/yr (ΔBIC 4.331).

![O − C of Kepler-498 b](figures/Kepler-498_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-498 b folded, Kepler](figures/Kepler-498_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-498 b subtracted; 227,072 points over 1459.45 d, white noise 222.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.4771 d | 88.05 | 1.55 | 5.778 | 85 | alias |
| 3.90588 d | 77.12 | 0.542 | 5.716 | 30 | alias |
| 1.639676 d | 51.36 | 0.511 | 5.705 | 71 | candidate |
| 1.378047 d | 51.36 | 0.415 | 5.589 | 84 | alias |
| 2.566716 d | 41.87 | 1.12 | 5.505 | 169 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

