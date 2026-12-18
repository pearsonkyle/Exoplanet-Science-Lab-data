# TIC 220432308

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 220432308 | 44 | 30 min, 10 min, 3 min | 266,999 | 2458327 to 2461046 |

## TIC 220432308 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 307 | folded (SNR 16.8) | — | 0.01472 +0.00049 −0.00047 | 88.89 +0.77 −1.03 | 0.137 +0.121 −0.095 | 6.96 +0.28 −0.28 | 3.659 +0.156 −0.133 | 217 +15 −14 | ok, not converged, 303 windows |

TESS: too shallow to time transit by transit; all 374 transits folded at one period: T0 2459687.23933 ± 0.00325, P 3.3300896 ± 0.0000138 d, 203 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 1080 m/s, mass < 7.825 M Jup (95%), e held.

![TIC 220432308 b folded, TESS](figures/TIC_220432308_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 220432308 b subtracted; 265,505 points over 2718.68 d, white noise 829.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 70.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.56123 d | 18640 | 3.98 | 269.6 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 642.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 160.2σ; odd/even depths differ by 176.8σ (25311 and 1398 ppm): an eclipsing binary at 171.1225 d?) |
| 92.81035 d | 17150 | 4.09 | 259.8 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 27, 651.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 290.8σ; odd/even depths differ by 296.2σ (38739 and 27 ppm): an eclipsing binary at 185.6207 d?) |
| 99.82237 d | 15650 | 4.05 | 248.2 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 25, 659.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 267.5σ; odd/even depths differ by 264.4σ (33823 and 101 ppm): an eclipsing binary at 199.6447 d?) |
| 89.03319 d | 14630 | 4.04 | 238.3 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 28, 664.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 189.6σ; odd/even depths differ by 186.5σ (186 and 23848 ppm): an eclipsing binary at 178.0664 d?) |
| 71.19301 d | 12560 | 4.06 | 220.7 | 12 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 35, 676.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 201.2σ; odd/even depths differ by 200.5σ (22948 and -11 ppm): an eclipsing binary at 142.3860 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

