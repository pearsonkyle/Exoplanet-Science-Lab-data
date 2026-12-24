# Kepler-1424

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122706631 | 9 | 30 min, 10 min, 2 min | 88,392 | 2458683 to 2460559 |
| Kepler | kplr005096590 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1424 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 45 | folded (SNR 11.2) | — | 0.00907 +0.00052 −0.00052 | 89.43 +0.38 −0.36 | 0.385 +0.193 −0.249 | 38.38 +3.05 −3.50 | 5.424 +0.327 −0.341 | 82 +10 −9 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 50 transits folded at one period: T0 2455680.95242 ± 0.00523, P 29.6093675 ± 0.000367 d, 79.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1424 b folded, Kepler](figures/Kepler-1424_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1424 b subtracted; 87,961 points over 1875.84 d, white noise 4868 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Listed: 82.55988 d (13870 ppm, SNR 11.99, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.55988 d | 13870 | 1.6 | 11.99 | 2 | threshold (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 13, 12.4σ; another planet's transit or a gap's edge?)) |
| 84.3427 d | 8727 | 2.23 | 9.469 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 61.92026 d | 7570 | 1.59 | 9.131 | 4 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 71.9) |
| 94.51433 d | 8197 | 1.88 | 8.665 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 86.51607 d | 8541 | 1.59 | 8.57 | 2 | alias (single event: one transit carries 86% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1424 b subtracted; 64,561 points over 1459.45 d, white noise 138.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 63.42169 d | 111.2 | 2.18 | 6.758 | 23 | candidate |
| 98.03707 d | 155.3 | 1.89 | 6.727 | 13 | candidate |
| 15.68018 d | 89.38 | 0.789 | 6.025 | 0 |  (0 transits with data) |
| 4.732838 d | 31.93 | 1.62 | 5.764 | 270 | candidate |
| 11.27185 d | 19.16 | 8.51 | 5.604 | 123 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)
