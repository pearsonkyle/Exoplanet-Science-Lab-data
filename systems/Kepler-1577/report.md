# Kepler-1577

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 240177285 | 1 | 2 min | 18,135 | 2460533 to 2460559 |
| Kepler | kplr010407482 | 15 | 29 min | 56,199 | 2454965 to 2456424 |

## Kepler-1577 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.22) | — | — | — | — | — | — | — | not run |
| Kepler | 185 | folded (SNR 12) | — | 0.01183 +0.00052 −0.00056 | 89.50 +0.34 −0.48 | 0.159 +0.158 −0.109 | 18.38 +0.67 −0.64 | 2.595 +0.113 −0.126 | 140 +13 −13 | ok, 166 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.22; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 200 transits folded at one period: T0 2455695.97620 ± 0.00236, P 6.3056164 ± 0.0000354 d, 140 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1577 b folded, Kepler](figures/Kepler-1577_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1577 b subtracted; 18,059 points over 25.8108 d, white noise 18450 ppm; periods 0.5 to 12.905 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.359206 d | 10730 | 0.471 | 5.485 | 8 | candidate |
| 4.704472 d | 12280 | 0.505 | 5.141 | 5 | alias |
| 1.444651 d | 8960 | 0.271 | 5.064 | 17 | candidate |
| 1.251106 d | 6495 | 0.429 | 4.884 | 19 | alias |
| 0.7220181 d | 4800 | 0.404 | 4.785 | 36 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1577 b subtracted; 55,971 points over 1459.45 d, white noise 324.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.39753 d | 126.9 | 5.55 | 6.604 | 34 | candidate (inconsistent depths: χ²/dof 4.7) |
| 4.162541 d | 68.53 | 2.11 | 6.094 | 282 | alias |
| 4.221821 d | 83.54 | 1.18 | 5.489 | 108 | alias |
| 5.832935 d | 49.9 | 3.81 | 5.268 | 198 | alias (inconsistent depths: χ²/dof 1.6) |
| 1.060497 d | 47.72 | 0.813 | 5.247 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

