# Kepler-714

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123499118 | 6 | 2 min | 99,781 | 2459391 to 2460533 |
| Kepler | kplr007585481 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-714 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 6.15) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | 169 | 2.09 | 0.07941 +0.00043 −0.00049 | 87.72 +0.16 −0.18 | 0.537 +0.030 −0.029 | 13.50 +0.26 −0.29 | 4.297 +0.019 −0.016 | 6306 +69 −78 | ok, 169 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.15; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 169 times over 3.9 yr; T0 2455698.029305 ± 0.000121, P 8.09888776 ± 2.4e-6 d; χ²ᵣ 1.203, scatter 2.6 min (median error 2.09 min). No flag.

No period stands out in the O − C.

Period change (not significant): 278.8 ± 405 ms/yr (ΔBIC 4.558).

![O − C of Kepler-714 b](figures/Kepler-714_b_oc.svg)

**Velocities:** no velocities.

![Kepler-714 b folded, Kepler](figures/Kepler-714_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-714 b subtracted; 99,336 points over 1142.48 d, white noise 32610 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 5.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.17876 d | 23060 | 3.19 | 7.608 | 2 | untested (single event: one transit carries 70% of the SNR²) |
| 87.5619 d | 21480 | 2.71 | 7.19 | 2 | alias (single event: one transit carries 72% of the SNR²) |
| 70.04952 d | 20570 | 2.94 | 7.186 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 5.34112 d | 8408 | 0.797 | 5.995 | 28 | candidate |
| 2.34474 d | 4695 | 1.02 | 5.401 | 58 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-714 b subtracted; 64,626 points over 1459.45 d, white noise 460.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.468081 d | 87.17 | 1.14 | 5.791 | 172 | candidate |
| 2.358386 d | 146.5 | 0.381 | 5.765 | 0 |  (0 transits with data) |
| 1.660687 d | 83.44 | 0.751 | 5.535 | 0 |  (0 transits with data) |
| 1.860453 d | 60.61 | 1.44 | 5.252 | 650 | candidate |
| 2.020969 d | 95.7 | 0.627 | 5.246 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

