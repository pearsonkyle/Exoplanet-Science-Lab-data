# Kepler-1528

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158487658 | 4 | 2 min | 64,295 | 2460313 to 2460559 |
| Kepler | kplr009761615 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1528 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 747 | folded (SNR 28) | — | 0.01104 +0.00046 −0.00045 | 88.67 +0.97 −1.38 | 0.157 +0.157 −0.115 | 6.64 +0.30 −0.24 | 2.037 +0.092 −0.088 | 122 +10 −10 | ok, 186 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 801 transits folded at one period: T0 2455693.93763 ± 0.00169, P 1.7911143 ± 0.00000717 d, 148 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1528 b folded, Kepler](figures/Kepler-1528_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1528 b subtracted; 63,941 points over 246.343 d, white noise 18810 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.7021 d | 20000 | 1.34 | 10.07 | 3 | untested (single event: one transit carries 64% of the SNR²; odd/even transits offset by 26.8 min (3.9σ): an eccentric eclipsing binary at 115.4042 d?) |
| 43.28457 d | 14980 | 2.21 | 9.165 | 3 | alias (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 1, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.6σ (2246 and 21636 ppm): an eclipsing binary at 86.5691 d?) |
| 33.35342 d | 15170 | 1.92 | 7.603 | 2 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 5.0σ (6124 and 26504 ppm): an eclipsing binary at 66.7068 d?) |
| 24.91095 d | 9410 | 2.52 | 7.237 | 4 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (5383 and 14812 ppm): an eclipsing binary at 49.8219 d?) |
| 29.78879 d | 17840 | 1.22 | 7.159 | 2 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1528 b subtracted; 64,572 points over 1459.45 d, white noise 233.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.358515 d | 48.61 | 0.475 | 5.207 | 0 |  (0 transits with data) |
| 2.856324 d | 45.15 | 1.12 | 5.134 | 133 | candidate |
| 1.344903 d | 42.73 | 0.557 | 5.022 | 0 |  (0 transits with data) |
| 0.9002045 d | 43.32 | 0.353 | 4.929 | 0 |  (0 transits with data) |
| 1.437872 d | 42.14 | 0.596 | 4.902 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

