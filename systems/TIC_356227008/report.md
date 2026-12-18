# TIC 356227008

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 356227008 | 15 | 30 min, 10 min, 3 min | 81,705 | 2458683 to 2460636 |

## TIC 356227008 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 114 | folded (SNR 9.4) | — | 0.02281 +0.00123 −0.00124 | 88.92 +0.76 −1.14 | 0.169 +0.170 −0.119 | 8.92 +0.46 −0.43 | 2.534 +0.137 −0.131 | 520 +58 −55 | ok, 114 windows |

TESS: too shallow to time transit by transit; all 134 transits folded at one period: T0 2459659.71934 ± 0.00307, P 2.9614337 ± 0.0000161 d, 503 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 2688 m/s, mass < 19.26 M Jup (95%), e held.

![TIC 356227008 b folded, TESS](figures/TIC_356227008_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 356227008 b subtracted; 81,253 points over 1952.61 d, white noise 1809 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.87635 d | 7241 | 3.02 | 18.75 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 28, 19.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.6σ; odd/even depths differ by 18.8σ (1259 and 16090 ppm): an eclipsing binary at 137.7527 d?) |
| 89.38446 d | 6094 | 3.62 | 17.26 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 21, 22.6σ; another planet's transit or a gap's edge?)) |
| 79.23215 d | 4588 | 4.04 | 16.24 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, 24.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.6σ; odd/even depths differ by 27.6σ (670 and 20068 ppm): an eclipsing binary at 158.4643 d?) |
| 82.4819 d | 5771 | 2.96 | 15.65 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 23, 22.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.3σ; odd/even depths differ by 13.7σ (10562 and 413 ppm): an eclipsing binary at 164.9638 d?) |
| 65.37778 d | 4372 | 3.79 | 15.41 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 25.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.3σ; odd/even depths differ by 28.4σ (20895 and 458 ppm): an eclipsing binary at 130.7556 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

