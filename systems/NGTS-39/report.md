# NGTS-39

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 453147896 | 5 | 30 min, 10 min, 3 min | 35,836 | 2458492 to 2460690 |

## NGTS-39 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | folded (SNR 50.1) | — | 0.09203 +0.00126 −0.00121 | 89.34 +0.02 −0.02 | 0.816 +0.012 −0.014 | 70.31 +1.41 −1.43 | 4.599 +0.061 −0.067 | 8470 +233 −221 | ok, 3 windows |

TESS: too shallow to time transit by transit; all 5 transits folded at one period: T0 2459575.03738 ± 0.00403, P 58.2123979 ± 0.000369 d, 9520 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (44 velocities: Gaia RVS, 44): the sets are too coarse for this planet: K < 619.5 m/s, mass < 12.59 M Jup (95%), e held. The catalogue: K 75.5 m/s, 1.467 M Jup, e 0.386.

![NGTS-39 b folded, TESS](figures/NGTS-39_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-39 b subtracted; 35,521 points over 2197.95 d, white noise 2059 ppm; periods 0.5 to 79.195 d; the periodogram's noise floor is SNR 317. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.28837 d | 437000 | 0.509 | 603.3 | 2 | unstable (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 37, -276.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 321.1σ; odd/even depths differ by 335.0σ (42400 and 587578 ppm): an eclipsing binary at 92.5767 d?) |
| 48.7959 d | 325700 | 0.509 | 540.3 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 36, -303.8σ; another planet's transit or a gap's edge?)) |
| 55.76674 d | 325900 | 0.508 | 540.2 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 31, -303.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 423.9σ; odd/even depths differ by 433.1σ (64360 and 587923 ppm): an eclipsing binary at 111.5335 d?) |
| 65.06111 d | 313900 | 0.552 | 539.6 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 27, -303.9σ; another planet's transit or a gap's edge?)) |
| 78.07313 d | 313500 | 0.552 | 539.3 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 22, -304.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 429.7σ; odd/even depths differ by 429.7σ (563988 and 63999 ppm): an eclipsing binary at 156.1463 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

