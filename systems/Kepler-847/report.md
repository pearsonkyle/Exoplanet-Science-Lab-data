# Kepler-847

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48352404 | 5 | 2 min | 78,388 | 2460313 to 2460559 |
| Kepler | kplr011493431 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-847 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 2.41) | — | — | — | — | — | — | — | not run |
| Kepler | 453 | folded (SNR 21.4) | — | 0.01477 +0.00107 −0.00107 | 87.34 +1.60 −1.21 | 0.402 +0.177 −0.239 | 8.67 +0.34 −0.31 | 1.921 +0.135 −0.183 | 218 +33 −30 | ok, 70 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 483 transits folded at one period: T0 2455694.95041 ± 0.00177, P 2.3432447 ± 0.00000984 d, 195 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-847 b folded, Kepler](figures/Kepler-847_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-847 b subtracted; 77,912 points over 246.341 d, white noise 16750 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 4.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.86497 d | 31470 | 1.27 | 12.1 | 2 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 2, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.4σ (20887 and 43861 ppm): an eclipsing binary at 115.7299 d?) |
| 48.28054 d | 16310 | 2.93 | 11.25 | 3 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 55.4; odd/even depths differ by 8.9σ; odd/even depths differ by 9.0σ (35080 and 7353 ppm): an eclipsing binary at 96.5611 d?) |
| 65.47072 d | 13640 | 3.19 | 10.16 | 3 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 2, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 5.9σ (3415 and 20003 ppm): an eclipsing binary at 130.9414 d?) |
| 33.16141 d | 11540 | 2.6 | 8.265 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 5, 9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.7σ (17243 and 3865 ppm): an eclipsing binary at 66.3228 d?) |
| 14.44572 d | 8602 | 1.81 | 7.966 | 7 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, 9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (15361 and 4060 ppm): an eclipsing binary at 28.8914 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-847 b subtracted; 51,336 points over 1459.45 d, white noise 352.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.42635 d | 341.1 | 1.73 | 6.403 | 15 | candidate |
| 30.21621 d | 203.2 | 1.97 | 5.898 | 33 | candidate |
| 1.648774 d | 88.71 | 0.519 | 5.803 | 0 |  (0 transits with data) |
| 2.199195 d | 132.9 | 0.313 | 5.78 | 0 |  (0 transits with data) |
| 1.70061 d | 104.5 | 0.378 | 5.71 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

