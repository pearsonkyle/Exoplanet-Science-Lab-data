# Kepler-1452

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137635103 | 8 | 30 min, 10 min, 2 min | 69,784 | 2458683 to 2460559 |
| Kepler | kplr003120904 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## Kepler-1452 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.83) | — | — | — | — | — | — | — | not run |
| Kepler | 32 | folded (SNR 15.7) | — | 0.01397 +0.00061 −0.00060 | 88.13 +0.11 −0.12 | 0.902 +0.011 −0.013 | 27.59 +1.39 −1.36 | 5.503 +0.148 −0.149 | 195 +17 −16 | ok, 32 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.83; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 34 transits folded at one period: T0 2455702.42068 ± 0.00467, P 42.9137223 ± 0.000472 d, 137 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1452 b folded, Kepler](figures/Kepler-1452_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1452 b subtracted; 69,404 points over 1875.84 d, white noise 4975 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.71114 d | 155900 | 0.727 | 65.46 | 0 | threshold (0 transits with data) |
| 61.80743 d | 155900 | 0.727 | 65.46 | 0 | threshold (0 transits with data) |
| 86.32669 d | 36750 | 6.95 | 52.76 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 38.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.8σ (-277 and 36856 ppm): an eclipsing binary at 172.6534 d?) |
| 68.99047 d | 36310 | 6.95 | 52.25 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 38.6σ; another planet's transit or a gap's edge?)) |
| 81.7561 d | 26230 | 6.95 | 45.79 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 48.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 58.9σ; odd/even depths differ by 58.8σ (3892 and 76767 ppm): an eclipsing binary at 163.5122 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1452 b subtracted; 65,055 points over 1470.38 d, white noise 131.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.88462 d | 60.31 | 9.72 | 6.299 | 15 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 9.0; odd/even depths differ by 4.7σ; odd/even depths differ by 4.1σ (112 and 33 ppm): an eclipsing binary at 187.7692 d?) |
| 6.578144 d | 39.79 | 1.23 | 5.703 | 98 | candidate |
| 31.26731 d | 26.66 | 13.5 | 5.529 | 42 | candidate |
| 16.0329 d | 28.12 | 6.1 | 5.505 | 82 | candidate (one transit deviates (epoch 29, 7.7σ; another planet's transit or a gap's edge?)) |
| 4.629761 d | 32.49 | 1.17 | 5.444 | 111 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

