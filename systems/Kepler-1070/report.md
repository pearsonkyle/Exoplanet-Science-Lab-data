# Kepler-1070

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26814296 | 4 | 2 min | 67,299 | 2460313 to 2460559 |
| Kepler | kplr011457726 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1070 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.03) | — | — | — | — | — | — | — | not run |
| Kepler | 216 | folded (SNR 26.2) | — | 0.01191 +0.00075 −0.00047 | 87.57 +1.50 −2.07 | 0.509 +0.232 −0.287 | 11.95 +1.62 −2.52 | 3.473 +0.073 −0.105 | 142 +19 −11 | ok, 212 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.03; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 233 transits folded at one period: T0 2455692.91944 ± 0.00296, P 6.2216000 ± 0.0000437 d, 133 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1070 b folded, Kepler](figures/Kepler-1070_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1070 b subtracted; 66,916 points over 246.343 d, white noise 10120 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.72455 d | 2589 | 3.51 | 6.38 | 7 | candidate |
| 0.9328171 d | 1286 | 0.805 | 5.855 | 98 | candidate |
| 1.962074 d | 2002 | 0.706 | 5.822 | 47 | candidate |
| 13.84908 d | 2113 | 3.49 | 5.668 | 8 | candidate |
| 0.7924069 d | 1496 | 0.442 | 5.595 | 119 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1070 b subtracted; 64,575 points over 1459.45 d, white noise 172.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.983346 d | 35.7 | 0.656 | 5.457 | 0 |  (0 transits with data) |
| 3.01024 d | 27.3 | 1.61 | 5.242 | 426 | candidate |
| 3.498736 d | 32.49 | 1.2 | 5.027 | 160 | alias |
| 5.183662 d | 41.68 | 1.05 | 4.944 | 36 | candidate |
| 5.43817 d | 29.22 | 2.15 | 4.881 | 248 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

