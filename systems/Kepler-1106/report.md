# Kepler-1106

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159649503 | 2 | 2 min | 35,290 | 2460507 to 2460559 |
| Kepler | kplr008164012 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1106 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 1069 | folded (SNR 37.3) | — | 0.01248 +0.00056 −0.00048 | 85.26 +3.40 −4.37 | 0.326 +0.232 −0.228 | 3.87 +0.31 −0.40 | 2.362 +0.155 −0.133 | 156 +14 −12 | ok, 223 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1144 transits folded at one period: T0 2455694.02088 ± 0.00189, P 1.2527568 ± 0.00000563 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1106 b folded, Kepler](figures/Kepler-1106_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1106 b subtracted; 35,106 points over 52.651 d, white noise 15750 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.653374 d | 4630 | 0.838 | 5.536 | 19 | candidate |
| 2.753947 d | 5112 | 0.62 | 4.979 | 17 | candidate |
| 8.816823 d | 6033 | 1.25 | 4.975 | 6 | candidate |
| 0.8847279 d | 2386 | 0.785 | 4.779 | 57 | alias |
| 0.6378551 d | 2515 | 0.471 | 4.508 | 76 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1106 b subtracted; 64,582 points over 1459.45 d, white noise 268.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.30264 d | 192.2 | 2.28 | 6.327 | 23 | candidate (one transit deviates (epoch 20, 5.2σ; another planet's transit or a gap's edge?)) |
| 43.90583 d | 168.2 | 1.97 | 6.071 | 30 | candidate |
| 6.070217 d | 80.14 | 1.15 | 5.964 | 78 | candidate |
| 1.567025 d | 45.99 | 0.597 | 4.798 | 0 |  (0 transits with data) |
| 1.236319 d | 35.64 | 0.737 | 4.657 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

