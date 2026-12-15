# Kepler-1626

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184559893 | 3 | 2 min | 55,152 | 2460313 to 2460559 |
| Kepler | kplr005551240 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1626 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.76) | — | — | — | — | — | — | — | not run |
| Kepler | 326 | folded (SNR 8.01) | — | 0.00949 +0.00069 −0.00072 | 86.67 +1.57 −1.12 | 0.479 +0.131 −0.218 | 8.17 +0.53 −0.50 | 3.437 +0.225 −0.215 | 90 +14 −13 | ok, 322 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.76; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 347 transits folded at one period: T0 2455695.61433 ± 0.00417, P 4.1395751 ± 0.000041 d, 93.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1626 b folded, Kepler](figures/Kepler-1626_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1626 b subtracted; 54,908 points over 246.345 d, white noise 18540 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.68443 d | 9370 | 17.8 | 8.194 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 39.60375 d | 5012 | 17.6 | 6.878 | 2 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (2987 and 8980 ppm): an eclipsing binary at 79.2075 d?) |
| 49.47081 d | 5268 | 16.2 | 6.862 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |
| 32.98054 d | 5268 | 16.2 | 6.862 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ (-619 and 5274 ppm): an eclipsing binary at 65.9611 d?) |
| 4.815075 d | 4751 | 1.46 | 5.59 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1626 b subtracted; 64,602 points over 1459.45 d, white noise 241.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.971475 d | 38.33 | 4.35 | 5.068 | 673 | candidate |
| 3.904529 d | 65.56 | 1.62 | 4.634 | 327 | unstable |
| 1.949182 d | 25.31 | 9.37 | 4.518 | 692 | alias |
| 3.804326 d | 42.01 | 5.88 | 4.49 | 356 | alias |
| 2.648808 d | 33.81 | 6.42 | 4.403 | 503 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

