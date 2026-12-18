# TOI-1659

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 288631580 | 22 | 2 min, 3 min | 345,870 | 2458683 to 2460663 |

## TOI-1659.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 85 | folded (SNR 10.9) | — | 0.01937 +0.00094 −0.00089 | 88.49 +0.71 −0.62 | 0.380 +0.131 −0.172 | 14.38 +0.65 −0.78 | 2.949 +0.116 −0.114 | 375 +37 −34 | ok, 85 windows |

TESS: too shallow to time transit by transit; all 108 transits folded at one period: T0 2459675.07620 ± 0.00168, P 5.8773927 ± 0.0000172 d, 385 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 287.1 m/s, mass < 2.575 M Jup (95%), e held.

![TOI-1659.01 folded, TESS](figures/TOI-1659.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1659.01, TOI-1659.02 subtracted; 344,283 points over 1979.44 d, white noise 823 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 73.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.59492 d | 41290 | 6.16 | 285 | 5 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 883.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 182.4σ; odd/even depths differ by 182.1σ (-142 and 58218 ppm): an eclipsing binary at 173.1898 d?) |
| 64.83909 d | 32640 | 6.07 | 270.7 | 5 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 24, 1035.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 279.5σ; odd/even depths differ by 280.1σ (-106 and 67461 ppm): an eclipsing binary at 129.6782 d?) |
| 58.64087 d | 32020 | 6.06 | 268.2 | 6 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 27, 1038.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 243.4σ; odd/even depths differ by 251.7σ (58306 and 93 ppm): an eclipsing binary at 117.2817 d?) |
| 88.01393 d | 31110 | 6.19 | 264.2 | 5 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 1038.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 241.7σ; odd/even depths differ by 242.3σ (218 and 57297 ppm): an eclipsing binary at 176.0279 d?) |
| 54.03041 d | 27830 | 5.9 | 250 | 6 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 1047.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 205.3σ; odd/even depths differ by 203.4σ (46696 and 448 ppm): an eclipsing binary at 108.0608 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

