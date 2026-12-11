# Kepler-1006

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271960115 | 4 | 2 min | 74,626 | 2460313 to 2460559 |
| Kepler | kplr007047922 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1006 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.55) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 29.1) | — | 0.01756 +0.00058 −0.00048 | 89.42 +0.36 −0.31 | 0.404 +0.155 −0.239 | 39.96 +2.91 −3.70 | 3.533 +0.049 −0.045 | 308 +21 −17 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.55; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455699.35964 ± 0.00304, P 19.7616988 ± 0.000143 d, 309 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1006 b folded, Kepler](figures/Kepler-1006_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1006 b subtracted; 74,306 points over 246.344 d, white noise 19780 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.715529 d | 5523 | 0.754 | 6.06 | 29 | candidate |
| 3.23318 d | 4384 | 0.93 | 5.741 | 33 | candidate |
| 66.54085 d | 8876 | 3.28 | 5.573 | 2 | candidate (single event: one transit carries 59% of the SNR²) |
| 9.645532 d | 5632 | 1.33 | 5.171 | 11 | candidate |
| 0.8990477 d | 3206 | 0.402 | 5.149 | 115 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1006 b subtracted; 64,560 points over 1459.45 d, white noise 205.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.52267 d | 50.46 | 2.95 | 6.019 | 126 | candidate |
| 7.829431 d | 76.3 | 0.855 | 5.736 | 0 |  (0 transits with data) |
| 5.260881 d | 65.01 | 0.813 | 5.717 | 0 |  (0 transits with data) |
| 2.237327 d | 60.4 | 0.4 | 5.677 | 0 |  (0 transits with data) |
| 10.9666 d | 91.86 | 0.815 | 5.595 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

