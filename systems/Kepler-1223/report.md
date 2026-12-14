# Kepler-1223

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164889945 | 4 | 2 min | 70,332 | 2460313 to 2460559 |
| Kepler | kplr008481129 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1223 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | folded (SNR 15.9) | — | 0.01348 +0.00041 −0.00044 | 89.72 +0.20 −0.24 | 0.161 +0.131 −0.113 | 32.63 +0.83 −0.80 | 3.798 +0.080 −0.102 | 182 +11 −12 | ok, 79 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455700.35194 ± 0.00337, P 16.3011426 ± 0.00013 d, 177 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1223 b folded, Kepler](figures/Kepler-1223_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1223 b subtracted; 69,983 points over 246.344 d, white noise 14860 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.03092 d | 13740 | 0.557 | 8.769 | 7 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 17, 8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.7σ (25184 and 6789 ppm): an eclipsing binary at 26.0618 d?) |
| 16.11213 d | 11970 | 0.514 | 7.482 | 7 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 14, 8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.0σ (7193 and 17034 ppm): an eclipsing binary at 32.2243 d?) |
| 10.06958 d | 9503 | 0.665 | 7.472 | 9 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 22, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.5σ; odd/even depths differ by 3.4σ (5161 and 13887 ppm): an eclipsing binary at 20.1392 d?) |
| 9.629986 d | 9514 | 0.563 | 7.378 | 10 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 23, 9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (15292 and 5516 ppm): an eclipsing binary at 19.2600 d?) |
| 14.44504 d | 10560 | 0.577 | 7.088 | 7 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 15, 9.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (20820 and 3018 ppm): an eclipsing binary at 28.8901 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1223 b subtracted; 64,565 points over 1459.45 d, white noise 245.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.26226 d | 226.7 | 2.88 | 7.239 | 15 | candidate (single event: one transit carries 72% of the SNR²; inconsistent depths: χ²/dof 15.2) |
| 71.05976 d | 161.3 | 3.3 | 6.208 | 17 | candidate |
| 6.579464 d | 63.4 | 1.83 | 5.988 | 204 | alias |
| 12.20671 d | 103.7 | 1.22 | 5.918 | 54 | alias |
| 13.43411 d | 86.96 | 1.9 | 5.818 | 98 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

