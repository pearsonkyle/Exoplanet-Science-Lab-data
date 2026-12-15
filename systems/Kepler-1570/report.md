# Kepler-1570

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 269270853 | 9 | 30 min, 10 min, 2 min | 84,566 | 2458683 to 2460559 |
| Kepler | kplr009366617 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1570 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | folded (SNR 8.18) | — | 0.00937 +0.00072 −0.00066 | 87.86 +0.27 −0.25 | 0.745 +0.052 −0.087 | 19.82 +1.00 −0.98 | 6.960 +0.811 −0.557 | 88 +14 −12 | ok, 51 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455687.08886 ± 0.00811, P 26.5488432 ± 0.000511 d, 79.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1570 b folded, Kepler](figures/Kepler-1570_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1570 b subtracted; 84,160 points over 1875.84 d, white noise 8620 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5254434 d | 1053 | 1.27 | 8.279 | 388 | threshold |
| 0.7006033 d | 1095 | 1.39 | 7.747 | 306 | threshold |
| 0.8760139 d | 1072 | 1.73 | 7.643 | 262 | threshold |
| 1.926621 d | 1694 | 1.34 | 7.131 | 111 | candidate |
| 1.224848 d | 1413 | 1.19 | 7.024 | 157 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1570 b subtracted; 64,569 points over 1459.45 d, white noise 223.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.765794 d | 58.25 | 0.636 | 5.845 | 0 |  (0 transits with data) |
| 26.14182 d | 77.66 | 2.92 | 5.429 | 51 | residue |
| 10.08395 d | 61.09 | 1.79 | 5.421 | 134 | candidate |
| 4.374765 d | 59.61 | 0.801 | 5.362 | 0 |  (0 transits with data) |
| 1.475138 d | 43.54 | 0.515 | 5.361 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

