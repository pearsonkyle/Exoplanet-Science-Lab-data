# Kepler-1800

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169814632 | 8 | 30 min, 10 min, 2 min | 83,483 | 2458683 to 2460559 |
| Kepler | kplr005211199 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-1800 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 290 | folded (SNR 21.5) | — | 0.00830 +0.00026 −0.00024 | 89.18 +0.54 −0.82 | 0.185 +0.167 −0.121 | 12.83 +0.51 −0.54 | 2.669 +0.081 −0.083 | 69 +4 −4 | ok, 283 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 320 transits folded at one period: T0 2455691.00928 ± 0.00235, P 4.5620349 ± 0.0000253 d, 75.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1800 b folded, Kepler](figures/Kepler-1800_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1800 b subtracted; 83,064 points over 1875.84 d, white noise 3693 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 11.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.83588 d | 90300 | 1.2 | 42.97 | 1 | threshold (1 transit with data) |
| 81.72135 d | 74400 | 2.93 | 41.89 | 1 | alias (1 transit with data) |
| 98.80837 d | 11970 | 11 | 24.57 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 29.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.9σ; odd/even depths differ by 34.9σ (1613 and 39921 ppm): an eclipsing binary at 197.6167 d?) |
| 73.12818 d | 11470 | 10.1 | 23.64 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 30.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.2σ; odd/even depths differ by 35.5σ (1649 and 41637 ppm): an eclipsing binary at 146.2564 d?) |
| 77.83462 d | 8357 | 9.92 | 20.29 | 4 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 34.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.4σ; odd/even depths differ by 14.9σ (1904 and 11887 ppm): an eclipsing binary at 155.6692 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1800 b subtracted; 65,040 points over 1470.42 d, white noise 120.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.94. Listed: 6.682345 d (41 ppm, SNR 10.96, 204 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.682345 d | 41 | 3.34 | 10.96 | 204 | threshold |
| 13.36467 d | 45.96 | 3.28 | 8.564 | 102 | alias |
| 20.04705 d | 49.44 | 3.32 | 7.678 | 69 | alias |
| 3.3411 d | 20.72 | 3.12 | 7.495 | 400 | alias (inconsistent depths: χ²/dof 1.3; odd/even depths differ by 7.7σ; odd/even depths differ by 7.8σ (42 and -1 ppm): an eclipsing binary at 6.6822 d?) |
| 26.73008 d | 56.57 | 2.86 | 7.006 | 52 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)
