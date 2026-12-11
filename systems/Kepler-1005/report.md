# Kepler-1005

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158215347 | 11 | 30 min, 10 min, 2 min | 100,859 | 2458683 to 2460559 |
| Kepler | kplr007668663 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1005 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 203 | folded (SNR 37.4) | — | 0.01370 +0.00060 −0.00067 | 86.80 +0.76 −0.72 | 0.776 +0.061 −0.100 | 13.87 +2.12 −1.65 | 2.336 +0.076 −0.066 | 188 +17 −18 | ok, 142 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 225 transits folded at one period: T0 2455690.28049 ± 0.00201, P 6.4980159 ± 0.0000308 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1005 b folded, Kepler](figures/Kepler-1005_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1005 b subtracted; 100,316 points over 1875.84 d, white noise 8089 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.44394 d | 17630 | 2.51 | 9.085 | 4 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 5, 5.2σ; another planet's transit or a gap's edge?)) |
| 96.50376 d | 23980 | 1.94 | 8.57 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 3, 4.7σ; another planet's transit or a gap's edge?)) |
| 90.81469 d | 27000 | 2.96 | 8.443 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 3, 3.8σ; another planet's transit or a gap's edge?)) |
| 98.61154 d | 6704 | 2.51 | 8.322 | 3 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 3, 8.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (18016 and 5471 ppm): an eclipsing binary at 197.2231 d?) |
| 77.01056 d | 6123 | 2.51 | 7.725 | 3 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 9, 3.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1005 b subtracted; 65,040 points over 1470.42 d, white noise 116.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.841194 d | 23.82 | 2.17 | 6.057 | 280 | alias |
| 49.95246 d | 58.29 | 3.55 | 6.051 | 27 | candidate (one transit deviates (epoch 22, 3.2σ; another planet's transit or a gap's edge?)) |
| 5.183225 d | 45.17 | 0.538 | 5.592 | 0 |  (0 transits with data) |
| 2.591597 d | 23.2 | 0.958 | 5.497 | 0 |  (0 transits with data) |
| 4.389695 d | 34.59 | 0.727 | 5.479 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

