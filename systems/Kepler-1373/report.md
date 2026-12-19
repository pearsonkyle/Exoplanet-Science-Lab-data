# Kepler-1373

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120627712 | 2 | 2 min | 34,465 | 2460480 to 2460533 |
| Kepler | kplr004138951 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1373 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 1037 | folded (SNR 14.6) | — | 0.00788 +0.00062 −0.00046 | 81.85 +5.35 −5.99 | 0.612 +0.200 −0.356 | 4.32 +0.89 −0.99 | 1.848 +0.127 −0.131 | 62 +10 −7 | ok, 1034 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1111 transits folded at one period: T0 2455694.53951 ± 0.0015, P 1.2912336 ± 0.0000046 d, 59.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (5 velocities: Gaia RVS, 5): the sets are too coarse for this planet: K < 47160 m/s, mass < 343.7 M Jup (95%), e held.

![Kepler-1373 b folded, Kepler](figures/Kepler-1373_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1373 b subtracted; 34,261 points over 53.2487 d, white noise 12580 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.221845 d | 2570 | 6.34 | 6.168 | 7 | alias (odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (4208 and 1564 ppm): an eclipsing binary at 14.4437 d?) |
| 14.32277 d | 5004 | 5.56 | 6.056 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 13.637 d | 4398 | 3.92 | 5.731 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 1.426574 d | 2984 | 0.698 | 5.502 | 35 | candidate |
| 1.168745 d | 2787 | 0.603 | 5.119 | 40 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1373 b subtracted; 64,572 points over 1459.45 d, white noise 212.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.56689 d | 137.5 | 4.12 | 5.733 | 12 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 10, 7.0σ; another planet's transit or a gap's edge?)) |
| 0.7829849 d | 26.21 | 0.579 | 4.825 | 0 |  (0 transits with data) |
| 1.858566 d | 23.61 | 1.52 | 4.545 | 691 | candidate |
| 1.938944 d | 20.67 | 2.06 | 4.526 | 687 | alias |
| 0.5901861 d | 25.65 | 0.371 | 4.364 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

