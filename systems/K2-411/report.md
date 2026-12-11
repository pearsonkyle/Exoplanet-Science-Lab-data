# K2-411

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 440701570 | 4 | 10 min, 3 min | 10,182 | 2459448 to 2461062 |
| K2 | ktwo210768568 | 1 | 29 min | 3,236 | 2457062 to 2457133 |

## K2-411 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.96) | — | — | — | — | — | — | — | not run |
| K2 | 22 | folded (SNR 8.86) | — | 0.00892 +0.00061 −0.00067 | 84.77 +1.34 −1.17 | 0.616 +0.100 −0.132 | 6.77 +0.45 −0.43 | 2.900 +0.241 −0.215 | 80 +11 −11 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.96; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 22 transits folded at one period: T0 2457096.98608 ± 0.00319, P 3.2149705 ± 0.000502 d, 83 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-411 b folded, K2](figures/K2-411_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-411 b subtracted; 10,128 points over 1614.17 d, white noise 1043 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.90379 d | 1034 | 3.1 | 6.6 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 12.44813 d | 902.7 | 2.88 | 6.437 | 4 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?)) |
| 2.297086 d | 489.5 | 1.38 | 6.169 | 28 | candidate |
| 36.61381 d | 952.9 | 5.49 | 6.156 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 0.7654653 d | 238.9 | 1.95 | 6.144 | 82 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-411 b subtracted; 3,206 points over 70.7143 d, white noise 71.1 ppm; periods 0.5 to 35.357 d; the periodogram's noise floor is SNR 5.58. Listed: 28.80084 d (527.3 ppm, SNR 21.29, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.80084 d | 527.3 | 3.55 | 21.29 | 3 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 1, -13.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.7σ; odd/even depths differ by 15.4σ (24 and 867 ppm): an eclipsing binary at 57.6017 d?) |
| 19.20256 d | 518 | 1.96 | 21.19 | 4 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 112.6; odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (434 and 606 ppm): an eclipsing binary at 38.4051 d?) |
| 11.51998 d | 325.8 | 2.85 | 17.62 | 7 | alias (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 78.1) |
| 14.38735 d | 287.6 | 3.49 | 16.04 | 5 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 102.5; odd/even depths differ by 12.9σ; odd/even depths differ by 12.5σ (10 and 482 ppm): an eclipsing binary at 28.7747 d?) |
| 5.761011 d | 194.3 | 1.84 | 13.85 | 12 | alias (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 57.1; odd/even depths differ by 12.3σ; odd/even depths differ by 11.2σ (29 and 349 ppm): an eclipsing binary at 11.5220 d?) |

![Periodogram, K2](figures/residual_k2.svg)

