# Kepler-1141

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159393734 | 11 | 30 min, 2 min | 152,553 | 2458683 to 2460559 |
| Kepler | kplr010531955 | 18 | 29 min | 65,283 | 2454954 to 2456424 |

## Kepler-1141 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 114 | not recovered (fold SNR 3.23) | — | — | — | — | — | — | — | not run |
| Kepler | 565 | folded (SNR 22.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.23; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 618 transits folded at one period: T0 2455687.98167 ± 0.00121, P 2.3445079 ± 0.0000067 d, 51.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1141 b subtracted; 151,853 points over 1875.82 d, white noise 2937 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.04102 d | 1416 | 1.8 | 7.016 | 5 | candidate |
| 89.75807 d | 1496 | 3.83 | 6.56 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 47.02904 d | 1338 | 2.13 | 6.409 | 4 | alias |
| 94.05839 d | 1592 | 1.95 | 6.389 | 3 | candidate |
| 75.24671 d | 1570 | 1.95 | 6.341 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1141 b subtracted; 65,073 points over 1470.42 d, white noise 75.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.78077 d | 38.25 | 7.52 | 6.266 | 13 | candidate |
| 74.51462 d | 37.46 | 6.2 | 6.091 | 17 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 6, 8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (18 and 57 ppm): an eclipsing binary at 149.0292 d?) |
| 0.5322126 d | 14.19 | 0.266 | 5.744 | 0 |  (0 transits with data) |
| 4.806445 d | 11.17 | 3.55 | 5.484 | 282 | alias (inconsistent depths: χ²/dof 1.5) |
| 0.7717361 d | 16.96 | 0.23 | 5.32 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

