# Kepler-1389

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279913347 | 4 | 2 min | 70,040 | 2460313 to 2460559 |
| Kepler | kplr008611257 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1389 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.4) | — | — | — | — | — | — | — | not run |
| Kepler | 15 | folded (SNR 13.5) | — | 0.01786 +0.00081 −0.00080 | 89.78 +0.06 −0.05 | 0.474 +0.080 −0.122 | 122.21 +4.97 −4.35 | 5.572 +0.250 −0.187 | 319 +29 −28 | ok, 15 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.4; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 15 transits folded at one period: T0 2455676.30886 ± 0.00469, P 99.2542634 ± 0.00111 d, 315 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1389 b folded, Kepler](figures/Kepler-1389_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1389 b subtracted; 69,686 points over 246.344 d, white noise 15010 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.43243 d | 12400 | 1.79 | 6.835 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 40.34594 d | 12370 | 1.79 | 6.83 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 62.349 d | 11930 | 1.65 | 6.473 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 37.4094 d | 11870 | 1.65 | 6.458 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 31.1745 d | 12210 | 1.52 | 6.449 | 2 | alias (single event: one transit carries 69% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1389 b subtracted; 64,590 points over 1459.45 d, white noise 271 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.40217 d | 225.9 | 2.26 | 6.292 | 17 | candidate |
| 11.43938 d | 95.38 | 1.76 | 6.207 | 115 | candidate |
| 47.26366 d | 147.4 | 2.72 | 6.082 | 29 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 23, 6.3σ; another planet's transit or a gap's edge?)) |
| 85.00747 d | 187.7 | 2.96 | 6.055 | 17 | candidate (one transit deviates (epoch 1, 3.9σ; another planet's transit or a gap's edge?)) |
| 14.51191 d | 81.98 | 2.77 | 5.993 | 90 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

