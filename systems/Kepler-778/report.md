# Kepler-778

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158484518 | 2 | 2 min | 34,763 | 2460507 to 2460559 |
| Kepler | kplr008288947 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-778 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.07) | — | — | — | — | — | — | — | not run |
| Kepler | 356 | folded (SNR 24.2) | — | 0.01815 +0.00061 −0.00056 | 89.02 +0.67 −0.81 | 0.208 +0.160 −0.142 | 12.06 +0.44 −0.49 | 2.352 +0.084 −0.081 | 329 +23 −20 | ok, 232 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 384 transits folded at one period: T0 2455695.04439 ± 0.00193, P 3.7557542 ± 0.0000172 d, 341 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-778 b folded, Kepler](figures/Kepler-778_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-778 b subtracted; 34,595 points over 52.6508 d, white noise 35050 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.230429 d | 11320 | 0.343 | 5.329 | 39 | candidate |
| 1.938432 d | 5830 | 1.87 | 5.07 | 26 | candidate |
| 3.398652 d | 12620 | 0.693 | 5.056 | 14 | candidate |
| 1.489195 d | 7917 | 0.729 | 4.869 | 31 | alias |
| 1.838571 d | 10440 | 0.542 | 4.863 | 24 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-778 b subtracted; 64,577 points over 1459.45 d, white noise 496.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.62987 d | 190.7 | 0.3 | 5.923 | 0 |  (0 transits with data) |
| 1.996232 d | 134.5 | 0.42 | 5.655 | 0 |  (0 transits with data) |
| 5.331256 d | 162.6 | 0.712 | 5.477 | 0 |  (0 transits with data) |
| 3.099586 d | 129.8 | 0.595 | 5.238 | 0 |  (0 transits with data) |
| 0.6585025 d | 68.62 | 0.389 | 4.872 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

