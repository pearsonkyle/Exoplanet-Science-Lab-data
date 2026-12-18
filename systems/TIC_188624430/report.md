# TIC 188624430

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 188624430 | 25 | 30 min, 10 min, 3 min | 149,971 | 2458765 to 2460636 |

## TIC 188624430 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 91 | folded (SNR 22.2) | — | 0.04358 +0.00107 −0.00106 | 87.92 +0.26 −0.29 | 0.644 +0.050 −0.055 | 17.79 +0.87 −0.96 | 2.197 +0.052 −0.045 | 1899 +94 −91 | ok, 89 windows |

TESS: too shallow to time transit by transit; all 116 transits folded at one period: T0 2459701.01011 ± 0.00192, P 6.2186283 ± 0.0000221 d, 1590 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 1733 m/s, mass < 15.61 M Jup (95%), e held.

![TIC 188624430 b folded, TESS](figures/TIC_188624430_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 188624430 b subtracted; 149,125 points over 1871.28 d, white noise 1982 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 38.5. Listed: 89.25065 d (125900 ppm, SNR 244.6, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.25065 d | 125900 | 2.57 | 244.6 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, -158.7σ; another planet's transit or a gap's edge?)) |
| 81.20616 d | 59090 | 2.96 | 174.2 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 22, 228.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 117.8σ; odd/even depths differ by 118.1σ (728 and 86803 ppm): an eclipsing binary at 162.4123 d?) |
| 90.06756 d | 62800 | 2.49 | 170.7 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 20, 223.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 106.8σ; odd/even depths differ by 106.9σ (939 and 88063 ppm): an eclipsing binary at 180.1351 d?) |
| 65.53432 d | 47450 | 2.53 | 148 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 28, 245.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 157.6σ; odd/even depths differ by 156.8σ (296 and 101036 ppm): an eclipsing binary at 131.0686 d?) |
| 68.70753 d | 40060 | 3.04 | 143.7 | 5 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 27, 257.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 154.3σ; odd/even depths differ by 156.9σ (85852 and 195 ppm): an eclipsing binary at 137.4151 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

