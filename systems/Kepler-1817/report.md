# Kepler-1817

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351804260 | 1 | 2 min | 15,527 | 2460313 to 2460340 |
| Kepler | kplr008410415 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1817 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 19.5) | — | 0.02569 +0.00073 −0.00066 | 89.49 +0.07 −0.06 | 0.593 +0.048 −0.057 | 66.70 +2.91 −2.46 | 4.236 +0.106 −0.085 | 660 +38 −33 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455683.07408 ± 0.00369, P 44.2993638 ± 0.000388 d, 606 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1817 b folded, Kepler](figures/Kepler-1817_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1817 b subtracted; 15,427 points over 26.6653 d, white noise 21770 ppm; periods 0.5 to 13.333 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.30689 d | 26250 | 0.573 | 6.222 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 7.06513 d | 12910 | 0.87 | 5.304 | 4 | candidate (single event: one transit carries 62% of the SNR²) |
| 7.697746 d | 18380 | 0.857 | 5.302 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 2.828346 d | 11410 | 0.601 | 5.163 | 7 | candidate |
| 5.295723 d | 12530 | 0.778 | 5.084 | 5 | candidate (single event: one transit carries 51% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1817 b subtracted; 64,604 points over 1459.45 d, white noise 410 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.538845 d | 212.6 | 0.654 | 6.077 | 0 |  (0 transits with data) |
| 18.80231 d | 206.9 | 1.36 | 5.938 | 51 | candidate |
| 11.00569 d | 155.6 | 1.05 | 5.258 | 17 | alias |
| 1.27334 d | 79.04 | 0.473 | 5.254 | 0 |  (0 transits with data) |
| 3.504288 d | 156.1 | 0.323 | 5.248 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

