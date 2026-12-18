# TIC 349520724

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349520724 | 44 | 30 min, 10 min, 3 min | 285,914 | 2458325 to 2461046 |

## TIC 349520724 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 137 | folded (SNR 17.4) | — | 0.03145 +0.00141 −0.00132 | 87.64 +0.21 −0.23 | 0.811 +0.034 −0.036 | 19.68 +1.06 −1.21 | 1.981 +0.094 −0.112 | 989 +91 −81 | ok, 133 windows |

TESS: too shallow to time transit by transit; all 161 transits folded at one period: T0 2459681.73646 ± 0.00165, P 7.9405129 ± 0.0000167 d, 953 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (55 velocities: Gaia RVS, 55): the sets are too coarse for this planet: K < 781.7 m/s, mass < 7.508 M Jup (95%), e held.

![TIC 349520724 b folded, TESS](figures/TIC_349520724_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 349520724 b subtracted; 283,746 points over 2720.51 d, white noise 1401 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 19.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.07209 d | 9140 | 3.92 | 75.69 | 14 | threshold (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 2677.2; odd/even depths differ by 15.1σ; odd/even depths differ by 14.4σ (10779 and 7257 ppm): an eclipsing binary at 158.1442 d?; odd/even transits offset by 13.1 min (7.9σ): an eccentric eclipsing binary at 158.1442 d?) |
| 88.00264 d | 12400 | 3.49 | 70.26 | 8 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 150.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 51.7σ; odd/even depths differ by 52.3σ (19007 and 91 ppm): an eclipsing binary at 176.0053 d?) |
| 92.02915 d | 10660 | 3.84 | 66.18 | 10 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 28, 153.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 74.4σ; odd/even depths differ by 74.7σ (244 and 24581 ppm): an eclipsing binary at 184.0583 d?) |
| 100.0071 d | 8598 | 3.83 | 59.97 | 10 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 26, 157.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 55.3σ; odd/even depths differ by 56.8σ (260 and 16325 ppm): an eclipsing binary at 200.0141 d?) |
| 55.47694 d | 9187 | 3.21 | 59.27 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 47, 158.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 68.2σ; odd/even depths differ by 68.9σ (21989 and 389 ppm): an eclipsing binary at 110.9539 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

