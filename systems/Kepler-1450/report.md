# Kepler-1450

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271162715 | 2 | 2 min | 35,611 | 2460507 to 2460559 |
| Kepler | kplr008826007 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1450 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 11.7) | — | 0.02168 +0.00132 −0.00118 | 89.49 +0.07 −0.06 | 0.680 +0.069 −0.073 | 76.18 +3.11 −2.94 | 4.182 +0.263 −0.371 | 470 +59 −50 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455682.44715 ± 0.00316, P 54.5078396 ± 0.000409 d, 423 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1450 b folded, Kepler](figures/Kepler-1450_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1450 b subtracted; 35,449 points over 52.654 d, white noise 30240 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.529411 d | 8089 | 0.188 | 5.359 | 94 | candidate |
| 2.614335 d | 9252 | 0.667 | 5.341 | 20 | candidate |
| 7.529057 d | 12240 | 1.07 | 5.297 | 7 | candidate |
| 7.908279 d | 14000 | 0.786 | 5.158 | 7 | candidate |
| 0.5012357 d | 5465 | 0.356 | 5.136 | 100 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1450 b subtracted; 64,559 points over 1459.45 d, white noise 429.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.83303 d | 228.4 | 1.5 | 5.826 | 51 | candidate |
| 34.50817 d | 296.1 | 1.13 | 5.823 | 8 | candidate |
| 4.400159 d | 112.8 | 0.892 | 5.471 | 0 |  (0 transits with data) |
| 2.80901 d | 121.1 | 0.495 | 5.445 | 0 |  (0 transits with data) |
| 6.046671 d | 105.7 | 1.37 | 5.384 | 173 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

