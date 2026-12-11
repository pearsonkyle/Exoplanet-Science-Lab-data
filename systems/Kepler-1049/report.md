# Kepler-1049

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158489095 | 12 | 30 min, 2 min | 168,758 | 2458683 to 2460559 |
| Kepler | kplr010525027 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1049 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 86 | not recovered (fold SNR 2.53) | — | — | — | — | — | — | — | not run |
| Kepler | 410 | folded (SNR 35.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.53; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 439 transits folded at one period: T0 2455694.15733 ± 0.0015, P 3.2734489 ± 0.0000117 d, 207 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1049 b subtracted; 167,976 points over 1875.84 d, white noise 8076 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.85. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.72864 d | 5166 | 3.98 | 7.8 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 93.49153 d | 6180 | 3.38 | 7.064 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 86.15703 d | 4405 | 4 | 6.808 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 91.99717 d | 4455 | 3.98 | 6.493 | 2 | alias (single event: one transit carries 82% of the SNR²) |
| 77.15342 d | 3212 | 2.21 | 6.252 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1049 b subtracted; 64,557 points over 1459.45 d, white noise 196 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.24593 d | 147.3 | 6.38 | 7.122 | 9 | residue (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 12, 7.3σ; another planet's transit or a gap's edge?)) |
| 68.21598 d | 201.8 | 1.34 | 6.708 | 11 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 0, 6.0σ; another planet's transit or a gap's edge?)) |
| 19.3426 d | 94.82 | 1.63 | 6.512 | 69 | candidate (one transit deviates (epoch 4, 5.1σ; another planet's transit or a gap's edge?)) |
| 6.043622 d | 49.71 | 1.6 | 5.965 | 215 | candidate |
| 4.307541 d | 57.15 | 0.845 | 5.894 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

