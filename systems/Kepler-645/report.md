# Kepler-645

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159381747 | 5 | 2 min | 85,993 | 2460313 to 2460559 |
| Kepler | kplr008161561 | 16 | 29 min, 59 s | 99,214 | 2454965 to 2456424 |

## Kepler-645 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | not recovered (fold SNR 2.68) | — | — | — | — | — | — | — | not run |
| Kepler | 371 | folded (SNR 55.5) | — | 0.01501 +0.00092 −0.00056 | 86.14 +2.36 −2.35 | 0.482 +0.184 −0.272 | 7.16 +0.81 −1.01 | 3.140 +0.048 −0.057 | 225 +29 −16 | ok, 367 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.68; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 405 transits folded at one period: T0 2455694.45175 ± 0.00264, P 3.2758239 ± 0.0000206 d, 232 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-645 b folded, Kepler](figures/Kepler-645_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-645 b subtracted; 85,505 points over 246.344 d, white noise 13230 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.23325 d | 8364 | 2.97 | 5.89 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 28.96272 d | 4599 | 4.19 | 5.521 | 4 | candidate (single event: one transit carries 73% of the SNR²) |
| 1.033558 d | 1233 | 1.56 | 5.37 | 119 | candidate |
| 0.5184987 d | 585.8 | 3.6 | 4.992 | 236 | alias |
| 37.85457 d | 6679 | 2.79 | 4.577 | 2 | candidate (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 4, 3.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-645 b subtracted; 98,887 points over 1459.45 d, white noise 176.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.55. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.7597 d | 138.8 | 2.49 | 5.994 | 14 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 10, 5.5σ; another planet's transit or a gap's edge?)) |
| 78.3798 d | 137.8 | 2.11 | 5.818 | 16 | candidate (one transit deviates (epoch 8, 4.3σ; another planet's transit or a gap's edge?)) |
| 42.94408 d | 78.82 | 3.7 | 5.728 | 27 | alias |
| 92.24454 d | 131.7 | 2.34 | 5.44 | 15 | alias (single event: one transit carries 57% of the SNR²) |
| 20.28946 d | 84.39 | 1.33 | 5.372 | 41 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

