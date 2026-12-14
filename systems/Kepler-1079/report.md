# Kepler-1079

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268932150 | 9 | 30 min, 10 min, 2 min | 84,108 | 2458683 to 2460559 |
| Kepler | kplr009304101 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1079 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 100 | folded (SNR 30.9) | — | 0.01164 +0.00062 −0.00053 | 88.31 +1.03 −0.98 | 0.577 +0.167 −0.315 | 19.38 +3.32 −3.49 | 4.358 +0.070 −0.080 | 135 +15 −12 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 111 transits folded at one period: T0 2455690.23822 ± 0.00389, P 13.2450978 ± 0.000121 d, 125 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1079 b folded, Kepler](figures/Kepler-1079_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1079 b subtracted; 83,690 points over 1875.84 d, white noise 3121 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9029376 d | 559 | 5.52 | 13.19 | 253 | threshold (secondary eclipse at phase 0.467, 72% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 1.354396 d | 587.3 | 4.88 | 9.926 | 166 | threshold (secondary eclipse at phase 0.675, 89% of the transit's depth (SNR 9.0): a companion that bright is a star (eclipsing binary)) |
| 1.805848 d | 619.5 | 5.14 | 9.634 | 125 | alias (secondary eclipse at phase 0.494, 87% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |
| 2.257339 d | 557.2 | 5.69 | 8.649 | 105 | threshold (secondary eclipse at phase 0.403, 95% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 2.70878 d | 538.4 | 6.09 | 8.226 | 87 | alias (secondary eclipse at phase 0.328, 97% of the transit's depth (SNR 7.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1079 b subtracted; 65,045 points over 1470.42 d, white noise 102.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.954079 d | 32.19 | 1.31 | 5.609 | 108 | candidate |
| 10.87649 d | 15.76 | 6.84 | 5.579 | 125 | candidate |
| 5.910522 d | 18.59 | 2.91 | 5.542 | 225 | candidate |
| 4.728631 d | 12.31 | 4.39 | 5.173 | 285 | candidate |
| 2.776707 d | 10.99 | 3.16 | 5.089 | 492 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

