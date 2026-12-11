# HD 213885

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 403224672 | 8 | 2 min | 125,910 | 2458325 to 2461233 |

## HD 213885 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 177 | folded (SNR 42.9) | — | 0.01467 +0.00019 −0.00017 | 80.80 +0.25 −0.26 | 0.628 +0.012 −0.013 | 3.93 +0.03 −0.04 | 1.593 +0.012 −0.013 | 215 +6 −5 | ok, not converged, 176 windows |

TESS: too shallow to time transit by transit; all 203 transits folded at one period: T0 2459779.41083 ± 0.00139, P 1.0082364 ± 0.00000167 d, 211 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

![HD 213885 b folded, TESS](figures/HD_213885_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 213885 b subtracted; 125,234 points over 2907.49 d, white noise 329.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.12. Listed: 98.23327 d (318.4 ppm, SNR 12.98, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.23327 d | 318.4 | 12.5 | 12.98 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 59.44755 d | 254.3 | 5.42 | 10.22 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 47, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 4.1σ (144 and 357 ppm): an eclipsing binary at 118.8951 d?) |
| 96.9202 d | 252.3 | 5.48 | 10.16 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 29, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 4.1σ (140 and 358 ppm): an eclipsing binary at 193.8404 d?) |
| 88.84352 d | 273.7 | 4.63 | 9.911 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 32, -2.6σ; another planet's transit or a gap's edge?)) |
| 77.1866 d | 207.9 | 4.58 | 9.767 | 3 | alias (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 36, -5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.3σ (316 and 23 ppm): an eclipsing binary at 154.3732 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

