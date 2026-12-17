# Kepler-559

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272488625 | 3 | 2 min | 56,022 | 2460340 to 2460559 |
| Kepler | kplr008043638 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-559 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 1.71) | — | — | — | — | — | — | — | not run |
| Kepler | 76 | 74 | 5.98 | 0.03387 +0.00053 −0.00053 | 89.35 +0.36 −0.25 | 0.339 +0.107 −0.179 | 29.95 +1.42 −1.38 | 4.374 +0.046 −0.042 | 1147 +36 −35 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.71; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 74 times over 3.9 yr; T0 2455677.402993 ± 0.000491, P 17.58753581 ± 2.1e-5 d; χ²ᵣ 1.02, scatter 6.575 min (median error 5.98 min). No flag.

No period stands out in the O − C.

Period change (not significant): 1001 ± 3390 ms/yr (ΔBIC 4.215).

![O − C of Kepler-559 b](figures/Kepler-559_b_oc.svg)

**Velocities:** no velocities.

![Kepler-559 b folded, Kepler](figures/Kepler-559_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-559 b subtracted; 55,802 points over 219.427 d, white noise 21060 ppm; periods 0.5 to 51.353 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.44531 d | 3889 | 6.37 | 5.623 | 7 | alias (single event: one transit carries 62% of the SNR²) |
| 0.856744 d | 3153 | 0.608 | 5.414 | 92 | candidate |
| 5.17951 d | 6434 | 0.824 | 5.361 | 16 | candidate |
| 1.277939 d | 3947 | 0.563 | 5.305 | 61 | candidate |
| 13.77682 d | 9217 | 1.03 | 5.282 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-559 b subtracted; 64,573 points over 1459.45 d, white noise 270.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.9502 d | 196.1 | 2.07 | 6.24 | 22 | candidate |
| 4.522832 d | 98.91 | 0.558 | 6.003 | 0 |  (0 transits with data) |
| 2.261407 d | 51.6 | 0.983 | 5.775 | 3 | alias |
| 2.024209 d | 76.45 | 0.389 | 5.728 | 0 |  (0 transits with data) |
| 4.312477 d | 76.82 | 0.712 | 5.321 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

