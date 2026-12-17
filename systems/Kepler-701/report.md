# Kepler-701

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121795464 | 3 | 2 min | 49,250 | 2460480 to 2460559 |
| Kepler | kplr006276477 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-701 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.36) | — | — | — | — | — | — | — | not run |
| Kepler | 128 | folded (SNR 47.5) | — | 0.02456 +0.00050 −0.00057 | 88.92 +0.36 −0.24 | 0.431 +0.077 −0.128 | 22.96 +1.11 −1.00 | 3.209 +0.048 −0.046 | 603 +25 −28 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455697.74495 ± 0.00274, P 10.3553384 ± 0.0000675 d, 621 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-701 b folded, Kepler](figures/Kepler-701_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-701 b subtracted; 48,969 points over 79.3178 d, white noise 23090 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.88398 d | 29500 | 1.76 | 6.768 | 2 | candidate (single event: one transit carries 91% of the SNR²) |
| 16.06146 d | 15390 | 1.58 | 6.707 | 3 | alias (single event: one transit carries 73% of the SNR²) |
| 26.39263 d | 15030 | 1.29 | 6.316 | 3 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?)) |
| 5.109974 d | 9615 | 0.842 | 6.03 | 10 | candidate |
| 1.242886 d | 4156 | 0.74 | 5.694 | 55 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-701 b subtracted; 64,590 points over 1459.45 d, white noise 324.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.87838 d | 160.7 | 1.63 | 5.867 | 55 | candidate |
| 1.384265 d | 67.55 | 0.439 | 5.315 | 0 |  (0 transits with data) |
| 2.421775 d | 63.95 | 0.842 | 5.217 | 0 |  (0 transits with data) |
| 8.341672 d | 99.58 | 1.13 | 5.127 | 54 | candidate |
| 1.879077 d | 56.9 | 0.774 | 5.082 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

