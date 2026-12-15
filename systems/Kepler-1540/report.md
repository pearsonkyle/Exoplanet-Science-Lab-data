# Kepler-1540

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237158408 | 8 | 30 min, 2 min | 124,859 | 2458683 to 2460533 |
| Kepler | kplr005938970 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1540 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.4) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | folded (SNR 22.7) | — | 0.05576 +0.01947 −0.00997 | 89.61 +0.02 −0.02 | 0.974 +0.027 −0.018 | 141.93 +5.62 −5.37 | 2.747 +0.148 −0.131 | 3109 +2550 −1013 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 11 transits folded at one period: T0 2455655.69544 ± 0.00187, P 125.4127744 ± 0.00057 d, 1220 ppm in the fold.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1540 b folded, Kepler](figures/Kepler-1540_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1540 b subtracted; 124,317 points over 1849.77 d, white noise 8383 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.95816 d | 8221 | 1.05 | 6.642 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 96.67402 d | 8210 | 1.05 | 6.635 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 68.59735 d | 7330 | 1.14 | 6.509 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 45.71017 d | 6186 | 1.05 | 6.488 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 91.42034 d | 6186 | 1.05 | 6.488 | 3 | alias (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1540 b subtracted; 49,940 points over 1426.41 d, white noise 239.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.48876 d | 126.7 | 3.66 | 5.781 | 24 | candidate (one transit deviates (epoch 29, 4.1σ; another planet's transit or a gap's edge?)) |
| 10.50316 d | 111.3 | 1.4 | 5.777 | 77 | candidate |
| 72.2691 d | 137.7 | 4.18 | 5.751 | 16 | candidate |
| 3.501021 d | 59.29 | 1.53 | 5.655 | 278 | alias |
| 66.71463 d | 169.3 | 3.05 | 5.654 | 15 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

