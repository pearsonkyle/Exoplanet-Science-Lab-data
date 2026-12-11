# K2-171

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 206241306 | 2 | 2 min | 25,467 | 2459448 to 2460828 |
| K2 | ktwo206049764 | 1 | 29 min | 2,997 | 2456977 to 2457046 |

## K2-171 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 5.1) | — | — | — | — | — | — | — | not run |
| K2 | 10 | not recovered (fold SNR 3.41) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.1; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.41; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-171 b subtracted; 25,351 points over 1380.39 d, white noise 3152 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 7.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.44428 d | 2549 | 2.84 | 8.888 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 1.527504 d | 319.6 | 5.49 | 5.406 | 25 | candidate |
| 3.058709 d | 461 | 5.14 | 5.388 | 13 | candidate (single event: one transit carries 57% of the SNR²) |
| 0.7645918 d | 225.6 | 4.77 | 4.987 | 48 | alias |
| 1.18711 d | 253.5 | 4.29 | 4.285 | 31 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-171 b subtracted; 2,439 points over 68.6913 d, white noise 123.7 ppm; periods 0.5 to 33.444 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.83514 d | 1285 | 3.93 | 12.62 | 1 |  (1 transit with data) |
| 3.970403 d | 413.9 | 3.04 | 11.7 | 11 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 13.4; odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (302 and 535 ppm): an eclipsing binary at 7.9408 d?) |
| 7.939507 d | 640.2 | 2.33 | 11.43 | 5 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ) |
| 15.87995 d | 624.7 | 2.85 | 11.31 | 4 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 6.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 25.42806 d | 720.3 | 5.7 | 10.57 | 3 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 1, -4.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 6.1σ (76 and 1028 ppm): an eclipsing binary at 50.8561 d?) |

![Periodogram, K2](figures/residual_k2.svg)

