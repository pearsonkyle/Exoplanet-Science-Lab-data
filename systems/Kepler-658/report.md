# Kepler-658

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164456041 | 3 | 2 min | 47,135 | 2460480 to 2460559 |
| Kepler | kplr010386984 | 28 | 29 min, 59 s | 773,202 | 2454965 to 2456424 |

## Kepler-658 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 3.88) | — | — | — | — | — | — | — | not run |
| Kepler | 973 | folded (SNR 58.3) | — | 0.02266 +0.00079 −0.00081 | 87.39 +1.54 −1.35 | 0.288 +0.136 −0.169 | 6.28 +0.23 −0.20 | 1.531 +0.051 −0.044 | 513 +37 −36 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1044 transits folded at one period: T0 2455693.97558 ± 0.00128, P 1.2870774 ± 0.0000039 d, 615 ppm in the fold.

Kepler fit: 99 of 396 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-658 b folded, Kepler](figures/Kepler-658_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-658 b subtracted; 46,867 points over 79.3176 d, white noise 21670 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.66956 d | 9500 | 1.19 | 5.797 | 6 | candidate |
| 1.105725 d | 4566 | 0.5 | 5.696 | 60 | candidate |
| 0.5576397 d | 4751 | 0.225 | 5.535 | 117 | candidate |
| 19.53442 d | 7206 | 2.69 | 5.53 | 4 | candidate (single event: one transit carries 65% of the SNR²) |
| 2.211623 d | 4353 | 0.899 | 5.246 | 31 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-658 b subtracted; 771,300 points over 1459.45 d, white noise 515.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.18624 d | 850 | 0.979 | 8.03 | 7 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 19.5; odd/even depths differ by 3.5σ) |
| 74.80425 d | 611.4 | 1.58 | 7.412 | 14 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 14, 12.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.7σ (394 and 1021 ppm): an eclipsing binary at 149.6085 d?) |
| 78.76421 d | 472.3 | 2.33 | 7.045 | 15 | alias (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 18.0; odd/even depths differ by 7.2σ; odd/even depths differ by 6.6σ (967 and 88 ppm): an eclipsing binary at 157.5284 d?) |
| 39.00033 d | 232.9 | 3.68 | 6.69 | 32 | alias (one transit deviates (epoch 16, 6.3σ; another planet's transit or a gap's edge?)) |
| 51.8141 d | 322.9 | 2.64 | 6.634 | 24 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 11.1; odd/even depths differ by 5.0σ; odd/even depths differ by 5.0σ (104 and 591 ppm): an eclipsing binary at 103.6282 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

