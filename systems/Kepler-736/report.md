# Kepler-736

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351909600 | 3 | 2 min | 46,055 | 2460480 to 2460559 |
| Kepler | kplr009513865 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-736 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.91) | — | — | — | — | — | — | — | not run |
| Kepler | 371 | folded (SNR 45.8) | — | 0.02370 +0.00050 −0.00041 | 88.94 +0.71 −0.79 | 0.211 +0.143 −0.141 | 11.29 +0.28 −0.39 | 2.435 +0.043 −0.046 | 562 +24 −19 | ok, 343 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.91; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 402 transits folded at one period: T0 2455692.87228 ± 0.00188, P 3.6014870 ± 0.000016 d, 655 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-736 b folded, Kepler](figures/Kepler-736_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-736 b subtracted; 45,800 points over 79.3177 d, white noise 37390 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.98092 d | 26300 | 1.53 | 6.197 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 9.316839 d | 11010 | 2.09 | 5.49 | 7 | candidate (single event: one transit carries 62% of the SNR²) |
| 4.951323 d | 14480 | 0.607 | 5.473 | 14 | candidate |
| 3.791728 d | 7854 | 1.55 | 5.298 | 17 | unstable |
| 2.476588 d | 5060 | 2.27 | 5.208 | 26 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-736 b subtracted; 64,589 points over 1459.45 d, white noise 501.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.762492 d | 190.6 | 1.05 | 5.918 | 19 | candidate |
| 1.048711 d | 84.15 | 0.527 | 5.469 | 0 |  (0 transits with data) |
| 3.128297 d | 108.4 | 0.893 | 5.326 | 0 |  (0 transits with data) |
| 3.382204 d | 125.1 | 0.688 | 5.137 | 0 |  (0 transits with data) |
| 0.6708167 d | 75.65 | 0.338 | 4.932 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

