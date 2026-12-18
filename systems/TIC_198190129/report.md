# TIC 198190129

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198190129 | 35 | 30 min, 2 min, 10 min, 3 min | 211,674 | 2458683 to 2460663 |

## TIC 198190129 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 96 | folded (SNR 26.4) | — | 0.03990 +0.00093 −0.00092 | 89.47 +0.35 −0.41 | 0.226 +0.156 −0.148 | 23.78 +0.72 −0.98 | 2.581 +0.051 −0.062 | 1592 +75 −73 | ok, 95 windows |

TESS: too shallow to time transit by transit; all 124 transits folded at one period: T0 2459670.18122 ± 0.00225, P 7.9480423 ± 0.0000313 d, 1500 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1640 m/s, mass < 11.94 M Jup (95%), e held.

![TIC 198190129 b folded, TESS](figures/TIC_198190129_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 198190129 b subtracted; 210,492 points over 1979.4 d, white noise 2775 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.26673 d | 1780 | 3.84 | 9.214 | 6 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 14, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 3.2σ (336 and 2105 ppm): an eclipsing binary at 170.5335 d?) |
| 80.78504 d | 1146 | 4.6 | 8.123 | 9 | alias (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 20.7; odd/even depths differ by 5.0σ; odd/even depths differ by 4.1σ (1702 and 516 ppm): an eclipsing binary at 161.5701 d?) |
| 42.63551 d | 1110 | 2.79 | 8.007 | 15 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 28, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.0σ (577 and 1997 ppm): an eclipsing binary at 85.2710 d?) |
| 58.19911 d | 1364 | 2.18 | 7.911 | 12 | candidate (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 14.5) |
| 51.99061 d | 964.2 | 3.36 | 7.725 | 16 | alias (inconsistent depths: χ²/dof 9.1; odd/even depths differ by 6.4σ; odd/even depths differ by 6.3σ (1823 and 252 ppm): an eclipsing binary at 103.9812 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

