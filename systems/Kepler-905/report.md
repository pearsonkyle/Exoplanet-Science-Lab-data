# Kepler-905

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159225367 | 9 | 30 min, 10 min, 2 min | 79,963 | 2458711 to 2460559 |
| Kepler | kplr009886661 | 16 | 29 min, 59 s | 114,967 | 2454965 to 2456424 |

## Kepler-905 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 3.71) | — | — | — | — | — | — | — | not run |
| Kepler | 239 | folded (SNR 37) | — | 0.01444 +0.00142 −0.00153 | 87.22 +0.46 −0.39 | 0.688 +0.082 −0.111 | 14.11 +0.48 −0.49 | 2.057 +0.245 −0.225 | 208 +43 −42 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 270 transits folded at one period: T0 2455693.04666 ± 0.00143, P 5.0827407 ± 0.0000173 d, 246 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-905 b folded, Kepler](figures/Kepler-905_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-905 b subtracted; 79,532 points over 1847.82 d, white noise 8372 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.56047 d | 42450 | 0.674 | 17.53 | 1 | threshold (1 transit with data) |
| 70.76658 d | 33880 | 0.664 | 15.57 | 2 | alias (one transit deviates (epoch 9, -4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 5.6σ (52309 and 26102 ppm): an eclipsing binary at 141.5332 d?) |
| 99.07468 d | 25900 | 0.876 | 14.65 | 2 | alias (one transit deviates (epoch 7, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 6.0σ (43441 and 19242 ppm): an eclipsing binary at 198.1494 d?) |
| 55.04102 d | 23480 | 1.04 | 14.56 | 2 | alias (one transit deviates (epoch 13, -3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ (18461 and 52415 ppm): an eclipsing binary at 110.0820 d?) |
| 66.24758 d | 16440 | 2.64 | 12.31 | 2 | alias (single event: one transit carries 86% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-905 b subtracted; 114,647 points over 1459.45 d, white noise 168.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.3238 d | 94.01 | 1.56 | 6.027 | 46 | candidate |
| 0.7672441 d | 34.84 | 0.281 | 5.663 | 47 | alias |
| 1.049236 d | 32.27 | 0.406 | 5.383 | 34 | alias |
| 0.5246214 d | 25.04 | 0.333 | 5.358 | 69 | alias |
| 3.332291 d | 45.73 | 0.586 | 5.123 | 10 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

