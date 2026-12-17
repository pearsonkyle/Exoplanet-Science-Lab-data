# Kepler-934

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159379942 | 3 | 2 min | 50,455 | 2460480 to 2460559 |
| Kepler | kplr007955580 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-934 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | folded (SNR 19.1) | — | 0.02619 +0.00082 −0.00078 | 89.43 +0.04 −0.04 | 0.758 +0.029 −0.034 | 75.96 +3.15 −2.88 | 3.874 +0.133 −0.129 | 686 +44 −40 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 27 transits folded at one period: T0 2455693.30346 ± 0.00314, P 55.6737318 ± 0.000415 d, 595 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-934 b folded, Kepler](figures/Kepler-934_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-934 b subtracted; 50,153 points over 79.318 d, white noise 25820 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.40877 d | 17290 | 5.38 | 7.173 | 2 | candidate (single event: one transit carries 98% of the SNR²) |
| 30.96869 d | 18330 | 4.84 | 7.04 | 2 | alias (single event: one transit carries 95% of the SNR²) |
| 14.99834 d | 12530 | 3.05 | 7.009 | 5 | candidate (one transit deviates (epoch 0, 2.9σ; another planet's transit or a gap's edge?)) |
| 18.64185 d | 12580 | 3.64 | 6.989 | 4 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 10.8) |
| 27.28103 d | 18710 | 4.64 | 6.76 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-934 b subtracted; 64,565 points over 1459.45 d, white noise 369.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.27507 d | 128.4 | 1.61 | 5.904 | 105 | candidate |
| 12.52415 d | 87.51 | 3.21 | 5.64 | 108 | alias |
| 3.635637 d | 87.13 | 0.907 | 5.485 | 0 |  (0 transits with data) |
| 6.382908 d | 108.2 | 1.01 | 5.424 | 10 | candidate |
| 5.215566 d | 82.1 | 1.41 | 5.373 | 213 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

