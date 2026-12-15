# Kepler-1746

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158722379 | 10 | 30 min, 10 min, 2 min | 100,910 | 2458683 to 2460559 |
| Kepler | kplr006766634 | 16 | 29 min, 59 s | 103,397 | 2454965 to 2456424 |

## Kepler-1746 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 4.09) | — | — | — | — | — | — | — | not run |
| Kepler | 5 | 5 | 4.87 | 0.05254 +0.00171 −0.00134 | 89.83 +0.02 −0.01 | 0.909 +0.014 −0.019 | 312.09 +25.19 −21.34 | 4.183 +0.137 −0.131 | 2760 +183 −139 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.09; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 3.5 yr; T0 2455682.354833 ± 0.001430, P 321.21295054 ± 1.0e-3 d; χ²ᵣ 0.4428, scatter 2.299 min (median error 4.87 min). No flag.

![O − C of Kepler-1746 b](figures/Kepler-1746_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-1746 b folded, Kepler](figures/Kepler-1746_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1746 b subtracted; 100,374 points over 1875.84 d, white noise 5589 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.501493 d | 693.7 | 5 | 7.109 | 72 | candidate |
| 48.50246 d | 2265 | 8.07 | 6.751 | 4 | candidate |
| 74.65933 d | 2524 | 8.07 | 6.699 | 3 | candidate |
| 70.02369 d | 2187 | 8.07 | 6.382 | 4 | candidate |
| 91.53179 d | 6029 | 3.72 | 6.144 | 2 | candidate (single event: one transit carries 55% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1746 b subtracted; 103,087 points over 1459.45 d, white noise 142.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.64352 d | 67.76 | 1.42 | 6.036 | 60 | candidate |
| 96.99234 d | 109.7 | 2.57 | 6.007 | 14 | candidate |
| 86.72691 d | 84.65 | 4.2 | 5.977 | 15 | candidate |
| 70.64153 d | 92.29 | 2.77 | 5.648 | 18 | alias |
| 12.38857 d | 36.27 | 2.62 | 5.447 | 107 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

