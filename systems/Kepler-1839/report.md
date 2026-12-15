# Kepler-1839

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27082730 | 9 | 2 min | 156,241 | 2459391 to 2460584 |
| Kepler | kplr011818607 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1839 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 267 | folded (SNR 13.7) | — | 0.01038 +0.00042 −0.00044 | 88.12 +1.18 −1.09 | 0.319 +0.164 −0.192 | 9.69 +0.53 −0.52 | 3.765 +0.206 −0.144 | 108 +9 −9 | ok, 260 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 287 transits folded at one period: T0 2455695.55387 ± 0.00324, P 5.0566927 ± 0.0000389 d, 104 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1839 b folded, Kepler](figures/Kepler-1839_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1839 b subtracted; 155,456 points over 1193.68 d, white noise 15980 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.89554 d | 4727 | 1.18 | 6.162 | 16 | candidate |
| 67.24311 d | 8295 | 2.18 | 5.762 | 3 | candidate |
| 94.84858 d | 7360 | 1.83 | 5.656 | 3 | candidate |
| 14.60313 d | 5133 | 0.785 | 5.155 | 14 | candidate |
| 5.89249 d | 2301 | 1.31 | 4.874 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1839 b subtracted; 64,555 points over 1459.45 d, white noise 293.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.234425 d | 133.7 | 0.8 | 6.134 | 0 |  (0 transits with data) |
| 43.22112 d | 188.5 | 1.75 | 5.837 | 30 | candidate |
| 1.470687 d | 59.57 | 0.481 | 5.282 | 0 |  (0 transits with data) |
| 2.774846 d | 67.23 | 0.7 | 5.242 | 0 |  (0 transits with data) |
| 1.782492 d | 63.39 | 0.513 | 5.234 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

