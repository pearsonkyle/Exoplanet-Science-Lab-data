# LHS 475

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 369327947 | 10 | 2 min | 163,139 | 2458627 to 2461151 |

## LHS 475 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 113 | folded (SNR 28.1) | — | 0.03123 +0.00074 −0.00080 | 87.04 +0.16 −0.18 | 0.798 +0.022 −0.022 | 15.42 +0.50 −0.54 | 0.656 +0.022 −0.016 | 975 +46 −50 | ok, 113 windows |

TESS: too shallow to time transit by transit; all 132 transits folded at one period: T0 2459888.30749 ± 0.000539, P 2.0291065 ± 0.0000015 d, 881 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43; left out as too coarse for this planet: ESPRESSO19 SINGLEHR21 · DRS 3.3.10): the sets are too coarse for this planet: K < 436.2 m/s, mass < 1.098 M Jup (95%), e held.

![LHS 475 b folded, TESS](figures/LHS_475_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LHS 475 b subtracted; 162,480 points over 2523.97 d, white noise 1179 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.64616 d | 884.4 | 4.46 | 9.809 | 2 | candidate (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 31, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (1328 and 538 ppm): an eclipsing binary at 161.2923 d?) |
| 85.92189 d | 1093 | 2.5 | 9.649 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 0, -2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (1524 and 632 ppm): an eclipsing binary at 171.8438 d?) |
| 74.53851 d | 996.2 | 2.71 | 9.446 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 5, -3.2σ; another planet's transit or a gap's edge?)) |
| 78.58785 d | 948.5 | 2.96 | 9.371 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 18, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (1401 and 483 ppm): an eclipsing binary at 157.1757 d?) |
| 71.02071 d | 957.6 | 2.94 | 9.296 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.5σ (1406 and 478 ppm): an eclipsing binary at 142.0414 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

