# Kepler-1855

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237189544 | 7 | 2 min | 123,088 | 2459391 to 2460533 |
| Kepler | kplr006183511 | 13 | 29 min | 50,173 | 2454965 to 2456391 |

## Kepler-1855 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 235 | part by part | — | 0.05801 +0.00304 −0.00284 | 87.92 +1.43 −2.06 | 0.227 +0.198 −0.154 | 6.20 +0.27 −0.38 | 0.928 +0.031 −0.028 | 3365 +362 −321 | ok, 230 windows |
| Kepler | 1412 | folded (SNR 18.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459404.55686 ± null, P 0.7310029 ± 0.0000186 d, 1060 ppm in the fold.

Kepler: too shallow to time transit by transit; all 1525 transits folded at one period: T0 2455677.42436 ± 0.000693, P 0.7273338 ± 0.00000122 d, 284 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1855 b folded, TESS](figures/Kepler-1855_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1855 b subtracted; 122,125 points over 1142.26 d, white noise 22040 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.43. Listed: 58.34958 d (30270 ppm, SNR 10.21, 3 transits); 87.52184 d (30010 ppm, SNR 9.56, 2 transits); 70.01206 d (24330 ppm, SNR 9, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.34958 d | 30270 | 3.05 | 10.21 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 87.52184 d | 30010 | 2.35 | 9.56 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 70.01206 d | 24330 | 3.04 | 9 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 91.65338 d | 12470 | 5.52 | 7.5 | 2 | candidate (single event: one transit carries 83% of the SNR²) |
| 73.3227 d | 12150 | 5.98 | 7.491 | 3 | candidate (single event: one transit carries 83% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1855 b subtracted; 50,020 points over 1426.41 d, white noise 627.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.62158 d | 421.7 | 0.581 | 6.157 | 0 |  (0 transits with data) |
| 45.86746 d | 410.4 | 2.52 | 6.024 | 22 | candidate (one transit deviates (epoch 28, 3.8σ; another planet's transit or a gap's edge?)) |
| 24.56687 d | 337.7 | 2.03 | 5.897 | 41 | candidate |
| 27.51911 d | 338.7 | 1.94 | 5.521 | 37 | candidate (one transit deviates (epoch 47, 3.9σ; another planet's transit or a gap's edge?)) |
| 14.30472 d | 334.4 | 0.845 | 5.083 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

