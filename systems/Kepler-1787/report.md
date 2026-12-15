# Kepler-1787

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158983401 | 5 | 2 min | 79,349 | 2460313 to 2460559 |
| Kepler | kplr010134152 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1787 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.83) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 26.8) | — | 0.01993 +0.00045 −0.00042 | 89.44 +0.13 −0.11 | 0.536 +0.073 −0.099 | 55.10 +3.30 −3.31 | 4.734 +0.068 −0.060 | 397 +18 −17 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 37 transits folded at one period: T0 2455695.58080 ± 0.00424, P 39.3135674 ± 0.000396 d, 372 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1787 b folded, Kepler](figures/Kepler-1787_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1787 b subtracted; 78,868 points over 246.343 d, white noise 16380 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6030199 d | 1243 | 1.91 | 6.783 | 188 | candidate |
| 10.14397 d | 3661 | 2.42 | 5.936 | 13 | candidate |
| 3.251307 d | 4529 | 0.649 | 5.808 | 34 | candidate |
| 2.410114 d | 2158 | 1.77 | 5.55 | 45 | candidate |
| 0.7225486 d | 1435 | 1.21 | 5.385 | 154 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1787 b subtracted; 64,567 points over 1459.45 d, white noise 219.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.54637 d | 200.9 | 1.66 | 6.928 | 22 | candidate |
| 31.27318 d | 168.6 | 1.12 | 6.625 | 12 | alias (one transit deviates (epoch 42, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ) |
| 12.03547 d | 60.39 | 2.78 | 6.004 | 111 | candidate |
| 12.18647 d | 94.08 | 1.14 | 5.832 | 32 | candidate |
| 7.327042 d | 80.47 | 0.883 | 5.81 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

