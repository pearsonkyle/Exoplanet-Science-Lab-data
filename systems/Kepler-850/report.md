# Kepler-850

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26751527 | 2 | 2 min | 33,382 | 2460507 to 2460559 |
| Kepler | kplr011032227 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-850 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.54) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 15.9) | — | 0.01538 +0.00058 −0.00057 | 86.76 +0.55 −0.54 | 0.678 +0.060 −0.076 | 11.95 +0.95 −0.77 | 3.477 +0.124 −0.128 | 237 +18 −17 | ok, 185 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 202 transits folded at one period: T0 2455695.55087 ± 0.00298, P 7.1930383 ± 0.0000509 d, 209 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-850 b folded, Kepler](figures/Kepler-850_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-850 b subtracted; 33,222 points over 52.654 d, white noise 34430 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.861556 d | 15050 | 0.27 | 5.532 | 25 | candidate |
| 2.368185 d | 12400 | 0.508 | 5.299 | 18 | candidate |
| 10.08891 d | 12840 | 1.65 | 5.204 | 5 | candidate |
| 0.6431372 d | 6714 | 0.395 | 5.06 | 72 | candidate |
| 2.481315 d | 11050 | 0.544 | 5.02 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-850 b subtracted; 64,571 points over 1459.45 d, white noise 418.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.539077 d | 155.6 | 0.602 | 5.64 | 0 |  (0 transits with data) |
| 4.881572 d | 109.2 | 0.895 | 5.168 | 0 |  (0 transits with data) |
| 2.362023 d | 75.1 | 0.862 | 5.025 | 0 |  (0 transits with data) |
| 4.15433 d | 78.37 | 1.33 | 4.885 | 213 | candidate |
| 3.095814 d | 73.79 | 1.11 | 4.869 | 110 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

