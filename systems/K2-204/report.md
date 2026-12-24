# K2-204

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 248351386 | 6 | 30 min, 2 min | 88,822 | 2458386 to 2460988 |
| K2 | ktwo220186645 | 1 | 29 min | 3,170 | 2457393 to 2457471 |

## K2-204 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| K2 | 9 | not recovered (fold SNR 4.86) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.86; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-204 b subtracted; 88,436 points over 2602.27 d, white noise 4559 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.18228 d | 11850 | 1.19 | 13.28 | 1 | threshold (1 transit with data) |
| 46.59116 d | 8720 | 1.81 | 13.2 | 2 | alias (single event: one transit carries 95% of the SNR²) |
| 57.34297 d | 8714 | 1.81 | 13.2 | 2 | alias (single event: one transit carries 95% of the SNR²) |
| 49.69724 d | 8737 | 1.81 | 13.2 | 2 | alias (single event: one transit carries 95% of the SNR²) |
| 74.54586 d | 8703 | 1.81 | 13.2 | 2 | alias (single event: one transit carries 95% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-204 b subtracted; 3,008 points over 77.8653 d, white noise 231.4 ppm; periods 0.5 to 38.933 d; the periodogram's noise floor is SNR 7. Listed: 19.80386 d (3042 ppm, SNR 28.09, 4 transits); 20.64947 d (3960 ppm, SNR 19.99, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.80386 d | 3042 | 10.2 | 28.09 | 4 | threshold (single event: one transit carries 98% of the SNR²; inconsistent depths: χ²/dof 245.7; odd/even depths differ by 22.6σ; odd/even depths differ by 20.4σ (480 and 5283 ppm): an eclipsing binary at 39.6077 d?) |
| 12.56222 d | 6024 | 1.4 | 25.96 | 1 | alias (1 transit with data) |
| 10.25296 d | 5981 | 0.917 | 25.01 | 0 | alias (0 transits with data) |
| 10.9042 d | 6491 | 0.937 | 24.46 | 0 | alias (0 transits with data) |
| 20.64947 d | 3960 | 2.98 | 19.99 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.2σ; odd/even depths differ by 11.5σ (6266 and 1697 ppm): an eclipsing binary at 41.2989 d?) |

![Periodogram, K2](figures/residual_k2.svg)
