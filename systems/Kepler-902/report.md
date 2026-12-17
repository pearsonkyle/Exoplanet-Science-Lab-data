# Kepler-902

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159172027 | 2 | 2 min | 30,889 | 2460480 to 2460559 |
| Kepler | kplr010006581 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-902 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.78) | — | — | — | — | — | — | — | not run |
| Kepler | 34 | 30 | 15.6 | 0.02568 +0.00089 −0.00070 | 89.54 +0.27 −0.23 | 0.431 +0.156 −0.246 | 54.13 +4.28 −5.38 | 5.271 +0.116 −0.105 | 660 +46 −36 | ok, 30 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.78; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 30 times over 3.8 yr; T0 2455737.167963 ± 0.001950, P 40.10980275 ± 1.9e-4 d; χ²ᵣ 1.058, scatter 15.61 min (median error 15.6 min). No flag.

No period stands out in the O − C.

Period change (not significant): -18220 ± 32400 ms/yr (ΔBIC 3.066).

![O − C of Kepler-902 b](figures/Kepler-902_b_oc.svg)

**Velocities:** no velocities.

![Kepler-902 b folded, Kepler](figures/Kepler-902_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-902 b subtracted; 30,713 points over 79.3181 d, white noise 21040 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.12895 d | 68240 | 0.569 | 13.36 | 1 |  (1 transit with data) |
| 25.94136 d | 67590 | 0.575 | 13.35 | 1 |  (1 transit with data) |
| 16.80053 d | 67060 | 0.585 | 13.32 | 1 |  (1 transit with data) |
| 28.56683 d | 69450 | 0.547 | 13.31 | 1 |  (1 transit with data) |
| 21.87581 d | 66830 | 0.589 | 13.31 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-902 b subtracted; 64,553 points over 1459.45 d, white noise 288.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.78206 d | 138.7 | 1.1 | 5.398 | 13 | candidate |
| 2.877131 d | 75.08 | 0.574 | 5.362 | 0 |  (0 transits with data) |
| 13.35589 d | 126.6 | 1.02 | 5.32 | 7 | alias |
| 37.94257 d | 144.5 | 2.09 | 5.193 | 33 | unstable |
| 3.011489 d | 64.41 | 0.764 | 5.154 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

