# Kepler-958

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158416263 | 11 | 30 min, 10 min, 2 min | 85,253 | 2458683 to 2460559 |
| Kepler | kplr009455325 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-958 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 4.18) | — | — | — | — | — | — | — | not run |
| Kepler | 137 | folded (SNR 61.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.18; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 148 transits folded at one period: T0 2455695.26115 ± 0.00165, P 9.7678386 ± 0.0000382 d, 513 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-958 b subtracted; 84,804 points over 1875.84 d, white noise 5330 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.78. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.46486 d | 4745 | 6.79 | 7.787 | 2 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 8, 3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (2763 and 7594 ppm): an eclipsing binary at 160.9297 d?) |
| 73.32427 d | 6383 | 4.11 | 7.557 | 3 | candidate (single event: one transit carries 79% of the SNR²) |
| 93.33309 d | 4887 | 6.79 | 7.413 | 3 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 7, 2.9σ; another planet's transit or a gap's edge?)) |
| 48.49855 d | 4021 | 4.85 | 7.16 | 4 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 14, 3.9σ; another planet's transit or a gap's edge?)) |
| 46.66605 d | 5218 | 3.19 | 6.758 | 4 | alias (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-958 b subtracted; 64,551 points over 1459.45 d, white noise 154.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.48. Listed: 82.99464 d (109.8 ppm, SNR 9.758, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.99464 d | 109.8 | 7.64 | 9.758 | 16 | threshold (inconsistent depths: χ²/dof 17.7; odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (48 and 173 ppm): an eclipsing binary at 165.9893 d?) |
| 99.19979 d | 138.5 | 5.4 | 9.228 | 13 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 13.7) |
| 89.40447 d | 110.1 | 6.73 | 8.984 | 15 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 15.2) |
| 58.5652 d | 108.7 | 3.85 | 8.229 | 23 | threshold (one transit deviates (epoch 21, 4.4σ; another planet's transit or a gap's edge?)) |
| 49.59998 d | 78.99 | 5.95 | 7.96 | 27 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 8.4; odd/even depths differ by 4.5σ; odd/even depths differ by 4.7σ (131 and 37 ppm): an eclipsing binary at 99.2000 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

