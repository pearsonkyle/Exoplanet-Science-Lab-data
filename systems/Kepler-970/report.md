# Kepler-970

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122069243 | 4 | 2 min | 71,141 | 2460313 to 2460559 |
| Kepler | kplr005526527 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-970 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.46) | — | — | — | — | — | — | — | not run |
| Kepler | 80 | folded (SNR 32.5) | — | 0.03665 +0.00138 −0.00111 | 88.65 +0.07 −0.07 | 0.871 +0.014 −0.019 | 36.99 +1.48 −1.37 | 1.946 +0.064 −0.059 | 1343 +103 −80 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.46; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 87 transits folded at one period: T0 2455695.80493 ± 0.00145, P 16.7364397 ± 0.0000577 d, 1010 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-970 b folded, Kepler](figures/Kepler-970_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-970 b subtracted; 70,744 points over 246.343 d, white noise 39070 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.57482 d | 283800 | 0.252 | 14.07 | 1 |  (1 transit with data) |
| 49.93428 d | 283500 | 0.252 | 14.06 | 1 |  (1 transit with data) |
| 55.29199 d | 54770 | 0.955 | 9.59 | 2 | untested (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 0, 6.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 8.5σ (28927 and 154537 ppm): an eclipsing binary at 110.5840 d?) |
| 15.19406 d | 81900 | 0.183 | 9.211 | 5 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 1, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.2σ (141266 and 30064 ppm): an eclipsing binary at 30.3881 d?) |
| 57.63703 d | 55090 | 0.812 | 8.957 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.7σ (28953 and 119254 ppm): an eclipsing binary at 115.2741 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-970 b subtracted; 64,494 points over 1459.45 d, white noise 312.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.212699 d | 104.9 | 23.4 | 13.75 | 152 | threshold (inconsistent depths: χ²/dof 2.1) |
| 96.23132 d | 611.1 | 6.3 | 13.4 | 15 | threshold (inconsistent depths: χ²/dof 27.2; odd/even depths differ by 9.8σ; odd/even depths differ by 9.7σ (92 and 991 ppm): an eclipsing binary at 192.4626 d?) |
| 93.97774 d | 584.2 | 5.91 | 11.96 | 14 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 29.1) |
| 92.21436 d | 620.7 | 5.4 | 11.95 | 13 | threshold (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 37.0) |
| 66.96584 d | 471.3 | 6.09 | 11.7 | 19 | residue (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 29.0) |

![Periodogram, Kepler](figures/residual_kepler.svg)

