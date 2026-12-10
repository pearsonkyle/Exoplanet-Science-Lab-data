# GJ 238

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 260708537 | 44 | 2 min | 716,785 | 2458325 to 2461046 |

## GJ 238 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 584 | folded (SNR 24.5) | — | 0.01290 +0.00037 −0.00039 | 87.88 +0.54 −0.39 | 0.392 +0.066 −0.097 | 10.62 +0.20 −0.21 | 1.175 +0.036 −0.030 | 167 +10 −10 | ok, 292 windows |

TESS: too shallow to time transit by transit; all 693 transits folded at one period: T0 2459686.10327 ± 0.00105, P 1.7446994 ± 0.00000233 d, 153 ppm in the fold.

TESS fit: 292 of 584 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![GJ 238 b folded, TESS](figures/GJ_238_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 238 b subtracted; 713,559 points over 2720.54 d, white noise 762 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 62.90395 d | 221 | 1.63 | 6.359 | 14 | candidate |
| 95.07028 d | 373 | 0.771 | 5.594 | 8 | candidate |
| 89.59673 d | 274.4 | 0.903 | 5.484 | 12 | candidate (inconsistent depths: χ²/dof 4.5) |
| 97.59324 d | 193.1 | 1.59 | 5.352 | 13 | candidate (single event: one transit carries 64% of the SNR²) |
| 75.67493 d | 145.2 | 2.24 | 5.302 | 16 | alias (single event: one transit carries 50% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.0σ (51 and 274 ppm): an eclipsing binary at 151.3499 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

