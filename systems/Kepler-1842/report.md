# Kepler-1842

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158216580 | 2 | 2 min | 30,244 | 2460480 to 2460533 |
| Kepler | kplr006846911 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1842 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 97 | folded (SNR 17.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455697.54483 ± 0.00111, P 14.0264195 ± 0.000037 d, 332 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1842 b subtracted; 30,035 points over 53.2488 d, white noise 16290 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.538837 d | 11250 | 0.847 | 6.363 | 5 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, 3.1σ; another planet's transit or a gap's edge?)) |
| 10.64963 d | 10600 | 1.21 | 6.329 | 4 | candidate (single event: one transit carries 70% of the SNR²) |
| 20.08862 d | 4598 | 9.37 | 6.14 | 3 | candidate (single event: one transit carries 73% of the SNR²) |
| 5.078642 d | 6061 | 1.48 | 6.046 | 9 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 1, 4.2σ; another planet's transit or a gap's edge?)) |
| 12.98437 d | 7009 | 2.4 | 5.76 | 4 | unstable (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1842 b subtracted; 64,585 points over 1459.45 d, white noise 265.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.495417 d | 91.52 | 0.941 | 6.017 | 0 |  (0 transits with data) |
| 2.741491 d | 82.11 | 0.428 | 5.606 | 0 |  (0 transits with data) |
| 3.412513 d | 82.25 | 0.531 | 5.591 | 0 |  (0 transits with data) |
| 11.83556 d | 79.72 | 1.66 | 5.126 | 109 | candidate |
| 5.203266 d | 74.56 | 0.805 | 5.046 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

