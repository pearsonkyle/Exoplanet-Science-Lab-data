# KOI-1257

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159647910 | 4 | 2 min | 70,548 | 2460313 to 2460559 |
| Kepler | kplr008751933 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## KOI-1257 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.38) | — | — | — | — | — | — | — | not run |
| Kepler | 17 | 17 | 1.29 | 0.07760 +0.00129 −0.00073 | 89.28 +0.46 −0.57 | 0.241 +0.163 −0.151 | 70.13 +1.82 −4.03 | 4.253 +0.044 −0.032 | 6022 +202 −112 | ok, 17 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.38; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 17 times over 3.8 yr; T0 2455699.975877 ± 0.000294, P 86.64766427 ± 6.4e-5 d; χ²ᵣ 1.99, scatter 1.6 min (median error 1.29 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13620 ± 10000 ms/yr (ΔBIC -0.8554).

![O − C of KOI-1257 b](figures/KOI-1257_b_oc.svg)

![KOI-1257 b folded, Kepler](figures/KOI-1257_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-1257 b subtracted; 70,156 points over 246.344 d, white noise 15150 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.35249 d | 2832 | 6.67 | 5.913 | 7 | candidate |
| 25.3457 d | 3919 | 7.14 | 5.796 | 4 | candidate (single event: one transit carries 50% of the SNR²) |
| 0.9848751 d | 2191 | 0.725 | 5.737 | 102 | candidate |
| 29.51958 d | 8601 | 1.65 | 5.731 | 3 | candidate |
| 15.89426 d | 6923 | 1.47 | 5.656 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-1257 b subtracted; 64,572 points over 1459.45 d, white noise 281.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.28277 d | 153.8 | 0.745 | 6.414 | 0 |  (0 transits with data) |
| 8.32623 d | 110.8 | 0.886 | 5.907 | 0 |  (0 transits with data) |
| 7.119747 d | 93.11 | 1.07 | 5.832 | 35 | candidate |
| 38.71472 d | 153.7 | 2.14 | 5.644 | 31 | candidate |
| 7.211237 d | 91.77 | 0.995 | 5.585 | 3 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

