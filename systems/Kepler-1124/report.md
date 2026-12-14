# Kepler-1124

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120963454 | 5 | 2 min | 86,966 | 2459391 to 2460533 |

## Kepler-1124 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 43 | not recovered (fold SNR 1.6) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.6; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1124 b subtracted; 86,586 points over 1142.48 d, white noise 49250 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 5.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.29548 d | 34380 | 3.82 | 9.129 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, -2.6σ; another planet's transit or a gap's edge?)) |
| 62.17806 d | 34380 | 3.82 | 9.129 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 17, -2.6σ; another planet's transit or a gap's edge?)) |
| 74.61269 d | 34400 | 3.83 | 9.107 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 14, -2.7σ; another planet's transit or a gap's edge?)) |
| 67.83278 d | 35410 | 3.52 | 9.03 | 3 | alias (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.2σ (47456 and 22112 ppm): an eclipsing binary at 135.6656 d?) |
| 75.71979 d | 44140 | 2.12 | 8.564 | 2 | candidate (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

